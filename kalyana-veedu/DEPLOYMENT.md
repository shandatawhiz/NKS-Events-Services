# Kalyana Veedu — publishing guide

The standalone wedding website is in `kalyana-veedu/index.html`. The workflow
`.github/workflows/deploy-kalyana-veedu.yml` publishes only this folder to
GitHub Pages; it does not build or modify the NKS frontend application.

## GitHub Pages

The deployment workflow requests GitHub Pages enablement and publishes the
folder on changes to this directory. Check the repository Actions tab for the
latest run and Pages deployment URL.

If GitHub requires a manual Pages setting, open repository Settings → Pages
and set Build and deployment Source to **GitHub Actions**.

Once the first deployment is successful, add **www.kalyanaveedu.in** under
Settings → Pages → Custom domain, then enable Enforce HTTPS when the
certificate is ready.

## DNS setup

At the domain registrar/DNS host, add:

| Type | Host / Name | Value / Target |
|---|---|---|
| CNAME | www | shandatawhiz.github.io |

For the bare domain `kalyanaveedu.in`, configure a redirect to
`https://www.kalyanaveedu.in`, or use your DNS provider's supported
ALIAS/ANAME or GitHub Pages A-record setup. Keep existing mail-related MX,
SPF, DKIM and DMARC records unchanged.

## Notes before public launch

- The live contact details in the website are the approved Kalyana Veedu
  phone numbers and `hello@thekalyanaveedu.in`.
- Replace illustrative gallery photos with actual project photographs
  before presenting them as completed work.
- Review the website content and WhatsApp enquiry links before launch.
