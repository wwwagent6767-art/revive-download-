# Revive OS Download

Official download website for Revive OS.

## Website behavior
- Responsive dark landing page with release, features, compatibility and installation notes.
- The download button remains disabled until `release.json` contains a published release and a direct HTTPS object URL.
- Downloads are handed to the browser. The browser saves to its configured Downloads folder (or asks the visitor where to save); the website does not store ISO files in localStorage.

## Publish a release
Update `release.json` only after the ISO build succeeds, the artifact is verified, and it has been uploaded to OCI Object Storage:

```json
{
  "status": "published",
  "version": "Revive OS Live AMD64",
  "download_url": "https://objectstorage.<region>.oraclecloud.com/n/<namespace>/b/<bucket>/o/revive-os-amd64.iso",
  "file_size": "about 1.9 GB",
  "notes": "Verified live ISO release."
}
```

The OCI bucket/object must be publicly readable (or use a suitable expiring download URL). Configure the object response with attachment disposition so browsers download it rather than display it.

## GitHub Pages
The workflow in `.github/workflows/pages.yml` publishes this static site. In repository Settings → Pages, select **GitHub Actions** as the build and deployment source if it is not already selected.

## OCI upload automation
The website can be deployed without OCI. To automate ISO uploads, configure GitHub Actions secrets for OCI credentials (never commit credentials). The upload workflow should consume only the successful ISO artifact from the latest successful Revive-OS build, verify SHA-256, then upload it to the configured bucket. OCI credentials and bucket details are not present in this repository yet.
