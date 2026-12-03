# Publishing websites with WebForge

WebForge can publish any generated page to this GitHub Pages repository. Every website is stored at `sites/<slug>/index.html`, keeping it separate from the builder.

## First-time setup

1. In WebForge, choose **Publish**.
2. Open GitHub token settings and create a **fine-grained personal access token**.
3. Select resource owner `yeoldmutantcarp`.
4. Choose **Only select repositories** and select `WebForge`.
5. Set the repository permission **Contents** to **Read and write**. Keep other permissions at their defaults.
6. Paste the token into the isolated publishing window and select **Connect GitHub**.

The token is held in the publisher window's memory only. It is not stored in WebForge local storage, included in your published page, or sent to any service other than `api.github.com`. Disconnecting or closing the window clears it.

## Publishing

Choose a short site address and press **Publish website**. The generated HTML is committed to `sites/<slug>/index.html` on the default branch.

Public URL format:

`https://mywebforge.mooo.com/sites/<slug>/`

Publishing to an existing address updates that website after confirmation. Publishing to a different address creates a separate site; it does not delete the older one.

All published websites are public. Do not publish passwords, private information, or content you do not have permission to share.
