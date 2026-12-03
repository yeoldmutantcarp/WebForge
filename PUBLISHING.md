# WebForge publishing

WebForge publishes websites directly to GitHub Pages through a private Railway backend. There is no personal-access-token field in the builder.

- Builder: https://yeoldmutantcarp.github.io/WebForge/
- Publisher API: https://webforge-publisher-api-production.up.railway.app/
- Published sites: https://yeoldmutantcarp.github.io/WebForge/<site-name>/

## One-time administrator setup

The GitHub App must be created by the owner of the GitHub account. Follow [GITHUB-APP-SETUP.md](GITHUB-APP-SETUP.md) to create it, install it on the WebForge repository only, and add its private settings to Railway.

Once the App is configured, the owner chooses **Publish → Connect GitHub** and completes GitHub's authorization flow. The browser keeps only a signed, expiring WebForge publisher session; the App private key and GitHub API credentials stay on Railway.

## Publishing a site

Choose a short site name using lowercase letters, numbers and hyphens, then select **Publish website**. The publisher creates or updates the `<site-name>/index.html` file on the `main` branch. For example, the name `my-site` publishes to:

https://yeoldmutantcarp.github.io/WebForge/my-site/

Published pages are public. Never place passwords, API keys, private information, or content you do not have permission to share in a published site.