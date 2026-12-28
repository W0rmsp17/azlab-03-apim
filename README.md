# Put API Management in front of an Azure Function

### Sign-in and a hidden function key, step by step

This tutorial puts **Azure API Management (APIM)** in front of a serverless function so that **only signed-in people** can use it. It builds on a previous lab, [the valet key pattern with no storage keys](https://github.com/W0rmsp17/azlab-02-valetkey), but you don't need to have done that one: everything you need to deploy is in this repo.

By the end you'll have:

- A Python Azure Function that hands out short-lived download links (a *user delegation SAS*) for files in a private blob container.
- API Management in front of it, on the near-free **Consumption** tier.
- An Entra ID check on every call (`validate-jwt`), so callers must present a valid sign-in token.
- A function key that **no caller ever sees**, because only APIM knows it.

> **Learning by prediction.** At a few points you'll see a *Stop and predict* box. Make a guess before you run the step, then open the answer. Being wrong first is where most of the learning happens.

---

## Contents

1. [The problem we're solving](#1-the-problem-were-solving)
2. [API Management in two minutes](#2-api-management-in-two-minutes)
3. [What it costs](#3-what-it-costs)
4. [Deploy the function](#4-deploy-the-function)
5. [Create API Management](#5-create-api-management)
6. [Import the function as an API](#6-import-the-function-as-an-api)
7. [Register the API in Entra ID](#7-register-the-api-in-entra-id)
8. [Require a sign-in token](#8-require-a-sign-in-token)
9. [Call it end to end](#9-call-it-end-to-end)
10. [Troubleshooting](#10-troubleshooting)
11. [Clean-up](#11-clean-up)

Before you clean up, [check yourself](#check-yourself) with five exam-style questions.

---

## 1. The problem we're solving

In the valet key lab, anyone holding the **function key** could ask for a download link. A function key is a shared password: everyone uses the same one, you can't tell callers apart, and if it leaks you have to rotate it for everybody.

What we want instead is a **front desk**:

```
                 ┌──────────────────────── API Management ────────────────────────┐
 Caller ──token──▶  check Entra token ─────────────▶ add function key (hidden)  ├──▶ Azure Function ──▶ Storage
   ▲             └────────────────────────────────────────────────────────────────┘          │
   └──────────────────────────────── short-lived download link ◀────────────────────────────┘
```

- Callers sign in with Entra ID and send a token.
- APIM turns away anyone without a valid token, **before the function even wakes up**.
- APIM adds the function key on the way through, so callers never need it.
- The function itself doesn't change at all.

## 2. API Management in two minutes

| Term | What it means here |
| --- | --- |
| **Gateway** | The front door. Every call to your API hits it first. |
| **API** | A group of related endpoints exposed through the gateway, with its own URL suffix. |
| **Operation** | One endpoint inside an API, for example `GET /get-download-link`. |
| **Backend** | The real service behind the API: our Function App. |
| **Policy** | XML rules that run on every call, in stages: *inbound* (on the way in), *backend*, *outbound* (on the way back) and *on-error*. Token checks and rate limits go in inbound. |
| **Product** | A bundle of APIs that callers subscribe to. |
| **Subscription key** | A key issued per subscription to a product. It identifies the **calling app**, not the person. |
| **Named value** | A setting stored in APIM, which policies reference as `{{name}}`. Can be marked secret, or point at Key Vault. |
| **JWT (token)** | The sign-in token from Entra ID. It identifies the **person** (or app) and what it's allowed to do. |

## 3. What it costs

- **API Management Consumption tier:** pay per call, with a monthly free allowance. A tutorial like this costs next to nothing. Check the [current pricing](https://azure.microsoft.com/pricing/details/api-management/).
- **Watch the tier when you create it.** Developer and above are billed by the hour whether you use them or not.
- **Azure Functions Flex Consumption and Storage:** cents at this scale.
- **Entra ID app registration:** free.

Delete everything when you're done (see [Clean-up](#11-clean-up)).

---

## 4. Deploy the function

If you already have the valet key function running from the previous lab, skip to step 5.

### 4.1 Resource group

Create a resource group, for example `azlab-03-apim`, in a region near you. Tagging it (for example `environment: lab`, `owner: you`) is a good habit.

### 4.2 Storage account for the files

| Setting | Value | Why |
| --- | --- | --- |
| Primary service | Blob storage | We're serving files |
| Redundancy | LRS | Fine for a lab |
| Allow storage account key access | **Off** | No long-lived keys anywhere |
| Default to Microsoft Entra authorization in the portal | **On** | Otherwise the portal tries keys and fails |
| Allow anonymous blob access | **Off** | Nothing public by URL alone |
| Minimum TLS | 1.2 | |
| Public network access | On | The caller's browser downloads straight from Storage |

Then create a private container, for example `files`, and upload a test image. Images are handy because they open straight in the browser.

> **You'll hit a 403 uploading, even as subscription Owner.** Owner is a *control plane* role: it manages the storage account, not the files inside. Give yourself **Storage Blob Data Contributor** on the storage account, wait a minute, then upload.

### 4.3 Function App

- **Plan:** Flex Consumption, Python.
- **Host storage:** let it create its own, separate from your files account. Use managed identity for host storage and Application Insights.
- **Identity:** a new **user-assigned managed identity** for this app.
- **Deployment:** connect this repo in **Deployment Center** with basic authentication **disabled**. Azure writes a GitHub Actions workflow that signs in with OIDC (no stored secret). Once it's committed, pull it and add this line under `with:` on the `Azure/functions-action` step, so Azure installs `requirements.txt`:

  ```yaml
  remote-build: true
  ```

### 4.4 Roles for the function's identity

| Role | Scope | Why |
| --- | --- | --- |
| Storage Blob Delegator | Files storage account | Lets the identity ask Storage for a temporary signing key |
| Storage Blob Data Reader | Files storage account or container | A link can never grant more than its signer has |

### 4.5 App settings on the Function App

| Setting | Value |
| --- | --- |
| `FILES_ACCOUNT_URL` | `https://<storage-account>.blob.core.windows.net` |
| `FILES_CONTAINER` | `files` |
| `AZURE_CLIENT_ID` | The managed identity's **client ID** (its Overview page) |

`AZURE_CLIENT_ID` matters: an app can carry several user-assigned identities, so the code needs to be told which one to sign in as.

### 4.6 Check it works on its own

```
https://<function-app-host>/api/get-download-link?code=<default function key>&file=<blob name>
```

You should get back JSON with a `url`. Open the URL and your image appears. (One `?` before the first parameter, `&` before each one after.)

---

## 5. Create API Management

1. In the portal, create an **API Management** service in the same resource group.
2. Give it a globally unique name, for example `apim-<something-unique>`. This becomes `https://<name>.azure-api.net`.
3. Fill in an organisation name and admin email (used for notifications and the developer portal).
4. **Pricing tier: Consumption.** Double-check this one.
5. Create it. Consumption is usually ready in a few minutes.

## 6. Import the function as an API

1. Open your API Management instance, then **APIs > Add API > Function App**.
2. Browse to your Function App and select the `get-download-link` function.
3. Give the API a URL suffix, for example `valet`. Callers will use `https://<apim-name>.azure-api.net/valet/get-download-link`.
4. Import.

Importing does more than it looks. It quietly creates:

- a **host key** in your Function App named `apim-<your-apim-name>`,
- a **named value** in APIM called `<function-app-name>-key` holding that key,
- a **backend** that sends it to the function in a header called `x-functions-key`.

> If your Function App doesn't appear in the import list, create the API manually instead: a blank HTTP API whose backend is `https://<function-app-host>/api`, a `GET /get-download-link` operation, a **secret named value** holding a function key, and an inbound policy `<set-header name="x-functions-key" exists-action="override"><value>{{your-named-value}}</value></set-header>`.

Try it from the API's **Test** tab. You should get the same JSON as before, without ever typing a function key.

<details>
<summary><b>Stop and predict:</b> where does the function key live now, and who can see it?</summary>

In APIM, as a named value, and APIM adds it to each call on the way to the function. Callers never see it. Header name matters: the function only recognises `x-functions-key`. Also note the two don't sync: rotate the host key and you must update the named value too.
</details>

---

## 7. Register the API in Entra ID

For APIM to check sign-in tokens, Entra needs to know your API exists, so it can issue tokens *for* it.

1. **Entra ID > App registrations > New registration.** Name it, for example, `valet-key-api`. Single tenant. No redirect URI needed.
2. **Expose an API:**
   - Set the **Application ID URI**. The default `api://<client-id>` is fine.
   - **Add a scope** named `access_as_user`, consentable by admins and users, with a short description.
3. **Authorize a client application:** under *Authorized client applications*, add the **Azure CLI** (`04b07795-8ddb-461a-bbee-02f9e1bf7b46`) and tick your scope. This lets you get a token with `az` later without a consent prompt.
4. **Manifest:** set `requestedAccessTokenVersion` to `2`. This makes Entra issue v2 tokens, which keeps the next step simple.
5. Note the **Application (client) ID** and your **Directory (tenant) ID** from the Overview page.

> **Delegated vs application permissions.** The scope you just made is a *delegated* permission: the token says "this app, acting for this signed-in person". That's what we want, because we're checking people.

## 8. Require a sign-in token

### 8.1 Named values

In APIM, go to **Named values** and add two (plain, not secret):

| Name | Value |
| --- | --- |
| `tenant-id` | Your directory (tenant) ID |
| `api-client-id` | The app registration's client ID |

### 8.2 The `validate-jwt` policy

Open your API, select **All operations**, then edit the **Inbound processing** policy code. Inside `<inbound>`, after `<base />`, add:

```xml
<validate-jwt header-name="Authorization"
              failed-validation-httpcode="401"
              failed-validation-error-message="Sign in required"
              require-scheme="Bearer">
    <openid-config url="https://login.microsoftonline.com/{{tenant-id}}/v2.0/.well-known/openid-configuration" />
    <audiences>
        <audience>{{api-client-id}}</audience>
        <audience>api://{{api-client-id}}</audience>
    </audiences>
    <issuers>
        <issuer>https://login.microsoftonline.com/{{tenant-id}}/v2.0</issuer>
    </issuers>
    <required-claims>
        <claim name="scp" match="any" separator=" ">
            <value>access_as_user</value>
        </claim>
    </required-claims>
</validate-jwt>
```

What each part checks:

| Part | Checks |
| --- | --- |
| `openid-config` | Downloads Entra's public signing keys, so APIM can verify the token wasn't forged |
| `audiences` | The token was issued **for this API**, not some other app |
| `issuers` | The token came from **your tenant** |
| `required-claims` | The token includes the `access_as_user` scope |

<details>
<summary><b>Stop and predict:</b> a call arrives with no token. What comes back, and does the function run?</summary>

A `401 Sign in required`, straight from APIM. The function never runs: check its **Invocations** tab and you won't see the call. That's the point of a gateway: bad requests are stopped at the door, not by your code.
</details>

---

## 9. Call it end to end

You'll need the **Azure CLI** on your own machine (not Cloud Shell; see Troubleshooting) and a subscription key: in APIM, open **Subscriptions** and copy the key of the built-in all-access subscription, or create a subscription to the product your API is in.

> **The APIM Test tab sends the subscription key for you**, so you only need to add the `Authorization` header there.

<details>
<summary><b>Stop and predict:</b> subscription key vs sign-in token. What's the difference, and do you need both?</summary>

- The **subscription key** identifies the *calling application* (and which product it subscribed to). APIM uses it for per-app rate limits, quotas and analytics. It's an API key, so it's not proof of who the person is.
- The **token** identifies the *person* (or service), is signed by Entra, expires, and carries their permissions.

In this tutorial you send both: the key because the API requires a subscription by default, the token for who's allowed in. The bonus lab uses the key for a per-app rate limit. If you didn't need per-app limits, you could untick **Subscription required** on the API and rely on the token alone.
</details>

**Bash**

```bash
az login --tenant <tenant-id>
TOKEN=$(az account get-access-token \
  --scope "api://<api-client-id>/access_as_user" \
  --query accessToken -o tsv)

curl -s \
  -H "Authorization: Bearer $TOKEN" \
  -H "Ocp-Apim-Subscription-Key: <subscription-key>" \
  "https://<apim-name>.azure-api.net/valet/get-download-link?file=<blob-name>"
```

**PowerShell**

```powershell
az login --tenant <tenant-id>
$token = az account get-access-token --scope "api://<api-client-id>/access_as_user" --query accessToken -o tsv

Invoke-RestMethod `
  -Headers @{ Authorization = "Bearer $token"; "Ocp-Apim-Subscription-Key" = "<subscription-key>" } `
  -Uri "https://<apim-name>.azure-api.net/valet/get-download-link?file=<blob-name>"
```

You should get back a `url`. Open it, and your file downloads straight from Storage.

Always wrap URLs in quotes in a terminal: an unquoted `&` tells the shell to run the command in the background and cuts your URL off.

**Try the failure cases too:**

| Change | Expected result |
| --- | --- |
| Remove the `Authorization` header | `401 Sign in required` from APIM |
| Send a token for a different scope (for example `https://graph.microsoft.com/.default`) | `401`: wrong audience |
| Remove the subscription key | `401` about a missing subscription key |

Debugging a `401`? In APIM's **Test** tab, press **Trace** instead of **Send**. The trace names the exact check that failed (issuer, audience, missing token).

Want to see what's inside your token? Paste it into [jwt.ms](https://jwt.ms) and look at `aud`, `iss` and `scp`.

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `401` from APIM with a token you're sure is valid | Token audience or issuer doesn't match the policy, often a v1 token | Set `requestedAccessTokenVersion` to `2` in the manifest and get a fresh token; check `aud` and `iss` at jwt.ms |
| `az account get-access-token` fails with a consent error (`AADSTS65001`) | The Azure CLI isn't authorised to request your scope | Add the Azure CLI as an authorised client application (step 7.3) |
| `get-access-token` fails with "not a supported MSI token audience" | You're in Cloud Shell, which gets tokens from its own managed identity and only knows Azure's built-in audiences | Run the Azure CLI on your own machine |
| `AADSTS500011`: resource principal not found in the tenant | The CLI is signed in to a different tenant | `az login --tenant <tenant-id>` |
| Consent error persists after adding the CLI as a client | The CLI has never been granted the scope | `az login --tenant <tenant-id> --scope api://<api-client-id>/.default`, then get the token again |
| Trace: `IDX10205` issuer validation failed, issuer `sts.windows.net` | The token is still v1 (often a cached one) | Check the manifest says `2`, run `az account clear`, sign in again and get a fresh token |
| Trace: `IDX10214` audience validation failed | v2 tokens carry the bare client ID in `aud`; the policy only lists `api://...` | Keep both `<audience>` lines from step 8 and confirm they saved in the policy code view |
| Trace: JWT not present | No `Authorization` header (the Test tab can drop it) | Add `Authorization: Bearer <token>` again |
| `401` "missing subscription key" | Subscription required, no key sent | Send `Ocp-Apim-Subscription-Key`, or untick *Subscription required* |
| `401` from the function, through APIM | APIM's key doesn't match, or the header name was changed | Header must be `x-functions-key`; check the named value matches the host key |
| `404` from APIM | Wrong API suffix or operation path | Check the API's URL suffix and the operation's URL in APIM |
| `500` "Could not create link" | The function's identity problem, not APIM | Check `AZURE_CLIENT_ID` and the two storage roles (step 4) |

Handy: Application Insights > **Logs** for the function:

```kusto
traces
| where severityLevel >= 3
| order by timestamp desc
```

## Check yourself

Five exam-style questions (AZ-305 flavour: design choices, not button names). Pick an answer before you open it.

**1.** Your function sits behind APIM on the **Consumption** tier. You must make sure the function only accepts calls that come through APIM, and you don't want to change tiers. What do you do?

- A. Add an access restriction on the Function App allowing only APIM's outbound IP addresses
- B. Turn on built-in authentication on the Function App, and have APIM call it with its managed identity (`authentication-managed-identity`)
- C. Put a private endpoint on the function and integrate APIM into the same VNet
- D. Rotate the function key every week

<details><summary>Answer</summary>

**B.** It's an identity gate: the function only accepts Entra tokens, and only APIM can get one for it. A fails because Consumption has no dedicated outbound IPs. C needs an APIM tier with VNet support. D shortens the window for a leaked key but still leaves a side door.
</details>

**2.** `validate-jwt` uses the **v2.0** OpenID configuration URL. Calls with a fresh token fail, and the trace shows `IDX10205: Issuer validation failed` with an issuer of `https://sts.windows.net/<tenant>/`. What's the cleanest fix?

- A. Remove the `openid-config` element
- B. Set `requestedAccessTokenVersion` to `2` in the API's app registration manifest, then get a new token
- C. Add a client secret to the app registration
- D. Change the failed validation code to 403

<details><summary>Answer</summary>

**B.** An `sts.windows.net` issuer means a **v1** token, but the v2 configuration expects `login.microsoftonline.com/<tenant>/v2.0`. The *API's* app registration decides the token version, so ask for v2 there. A would also remove the signing keys. C and D change nothing about the token.
</details>

**3.** After that change, calls fail with `IDX10214: Audience validation failed`. The policy lists only `api://<client-id>` as an audience. Why?

- A. v2 tokens put the app's bare client ID in `aud`
- B. The token has expired
- C. The scope name is wrong
- D. The caller's tenant is different

<details><summary>Answer</summary>

**A.** v1 tokens carry the Application ID URI (`api://…`) in `aud`, while v2 tokens carry the plain client ID. APIM compares the text exactly, so list both while you move over. An expired token gives a lifetime error, not an audience error.
</details>

**4.** What does APIM need in order to check that an Entra token is genuine?

- A. A managed identity with the Directory Readers role
- B. The app registration's client secret
- C. Nothing extra: it downloads Entra's public signing keys from the OpenID configuration URL
- D. A call to Microsoft Graph for every request

<details><summary>Answer</summary>

**C.** Entra signs every token with a private key and publishes the matching public keys. APIM checks the signature against those, then checks the issuer and audience. No identity, no secret and no call per request. Think of checking a passport's hologram rather than phoning the passport office.
</details>

**5.** A new requirement says each **signed-in person** may make 10 calls a minute. You're on Consumption. What's the right design?

- A. Add `rate-limit calls="10" renewal-period="60"` to inbound
- B. Move to a tier that supports `rate-limit-by-key`, and key it on the token's user ID claim
- C. Lower the Function App's maximum instance count
- D. Give every user their own subscription key

<details><summary>Answer</summary>

**B.** `rate-limit` counts per *subscription*, which is usually one per calling app, not per person, and `rate-limit-by-key` isn't available on Consumption. On a tier that has it, you can key on the user's ID from the token. C throttles everyone together. D works on paper but doesn't scale and mixes up apps and people.
</details>

## 11. Clean-up

1. Delete the **resource group**. That removes APIM, the Function App, storage and the managed identity.
2. Delete the **app registration** in Entra ID. It doesn't live in a resource group, so deleting the group leaves it behind.
3. Remove the role assignment you gave yourself if it was on a scope outside the resource group.
4. If you pasted the function's *default* key anywhere while testing (a browser, chat or ticket) and you're keeping the app, renew it on the function's **Function keys** page. APIM uses its own `apim-<name>` host key, so nothing breaks.

---

### Bonus lab (separate repo)

Two hardening steps, kept out of this lab so it stays short:

- **Rate limiting:** `rate-limit` per subscription, and why `rate-limit-by-key` (per person) isn't available on Consumption.
- **Closing the side door:** making sure nobody can skip APIM and call the function directly, from key hygiene to Easy Auth with APIM's managed identity.

### Coming next

Rebuild this whole setup in **Terraform**: remote state, a GitHub Actions pipeline with OIDC, and a tear-down and rebuild to prove it's all code.

### Licence

[MIT](LICENSE)
