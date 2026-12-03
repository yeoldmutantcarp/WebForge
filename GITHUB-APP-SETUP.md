# WebForge GitHub App setup

This is a one-time setup for the server-side publisher. **Do not put GitHub private keys, OAuth client secrets, or access tokens in WebForge HTML or send them in chat.** Store them only in Railway's private service variables.

## 1. Create the GitHub App

Open [GitHub Developer Settings → New GitHub App](https://github.com/settings/apps/new) while signed in as the owner of `yeoldmutantcarp/WebForge`.

Use these settings:

- **GitHub App name:** `WebForge Publisher` (choose a slightly different unique name if GitHub says it is taken).
- **Homepage URL:** `https://yeoldmutantcarp.github.io/WebForge/`
- **Callback URL:** `https://webforge-publisher-api-production.up.railway.app/auth/callback`
- **Setup URL:** `https://webforge-publisher-api-production.up.railway.app/auth/install-callback`
- **Webhook:** turn Active off. This publisher does not need webhooks.
- **Repository permissions → Contents:** Read and write.
- Leave Metadata at its default read-only permission.
- **Where can this GitHub App be installed?** Only on this account.

Create the App. In the App settings, note its **App ID**, **Client ID**, and **App slug** (the slug is the final part of the App's settings URL). Generate a **Client secret** and a **private key**. Keep the downloaded `.pem` private key private.

## 2. Install the App on WebForge

Use the App's **Install App** page. Install it on the `yeoldmutantcarp` account and choose **Only select repositories → WebForge**. The App must have Contents: Read and write permission for that repository.

## 3. Add the App settings to Railway

Open the [WebForge Publisher service variables](https://railway.com/project/3ff40ae5-44a2-48d7-91b8-ac146ff2bf07/service/3f7fe921-a62f-4f4c-9439-5c195054fee7?environmentId=16c5e369-fb42-45c1-83f9-a023d1650d2a) and add these variables:

| Variable | Value |
|---|---|
| `GITHUB_APP_ID` | The App ID |
| `GITHUB_APP_PRIVATE_KEY` | Entire contents of the downloaded PEM file |
| `GITHUB_APP_SLUG` | The App's URL slug |
| `GITHUB_APP_CLIENT_ID` | The Client ID |
| `GITHUB_APP_CLIENT_SECRET` | The generated Client secret |
| `WEBFORGE_SESSION_SECRET` | A fresh random secret of at least 32 characters |

For a random session secret on Windows PowerShell, run:
```powershell
[Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```
Copy the output into Railway's `WEBFORGE_SESSION_SECRET` variable.

When all six variables have been saved, Railway will redeploy the publisher. Its health endpoint should then report `configured: true`:
`https://webforge-publisher-api-production.up.railway.app/health`

## 4. Publish

Open [WebForge](https://yeoldmutantcarp.github.io/WebForge/), select **Publish**, then **Connect GitHub**. Complete the GitHub installation/authorization window. After that, choose a site name and press **Publish website**.

A site named `my-site` appears at:
`https://yeoldmutantcarp.github.io/WebForge/my-site/`

The browser receives only a signed, time-limited WebForge publishing session. The GitHub App private key remains in Railway.
