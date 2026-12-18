# Kalyana Veedu — publishing guide

The standalone wedding website is in `kalyana-veedu/index.html`. The workflow
`.github/workflows/deploy-kalyana-veedu.yml` publishes only this folder to
GitHub Pages; it does not build or modify the NKS frontend application.

## One-time GitHub setup

1. Open the repository Settings → Pages.
2. Under Build and deployment, set Source to **GitHub Actions**.
3. Under Custom domain, enter **www.kalyanaveedu.in** and save.
4. Enable Enforce HTTPS after GitHub has issued the certificate.

## DNS setup

After saving the custom domain in GitHub Pages, create this DNS record at
the domain registrar/DNS host:

| Type | Host / Name | Value / Target |
|---|---|---|
| CNAME | www | shandatawhiz.github.io |

If the bare domain `kalyanaveedu.in` should also resolve, configure it as a
redirect to `https://www.kalyanaveedu.in`, or use the DNS provider's
supported apex ALIAS/ANAME or GitHub Pages A-record configuration. Do not
remove existing mail-related MX, SPF, DKIM or DMARC records.

DNS changes can take time to propagate. Confirm the website and HTTPS before
announcing the domain.

## Publish

After selecting GitHub Actions as the Pages source, open Actions → Deploy
Kalyana Veedu to GitHub Pages → Run workflow. Later edits under
`kalyana-veedu/` deploy automatically when pushed to `main`.

## Notes

- The website's public contact details are currently set to the approved
  Kalyana Veedu email, website and phone numbers.
- Replace illustrative gallery photos with actual project photographs before
  presenting them as completed work.
- Review all website text and enquiry links before public launch.
