# MODCODE + TeraBox integration

## Research result

TeraBox has an official Open Platform/API documentation page: https://www.terabox.com/integrations and https://www.terabox.com/integrations/docs?lang=en.

The official integration is OAuth-based and requires an application registration/approval. TeraBox issues `client_id`, `client_secret`, and `private_secret` (and a test client ID). The website sends the user to TeraBox to authorize; the authorization code is exchanged server-side for access/refresh tokens. The docs say access tokens expire after about 2 days and refresh tokens after 30 days. The authorization code is short-lived and single-use.

After OAuth, the backend must call `/oauth/tokeninfo` to obtain the account-specific `api_domain` and `upload_domain`. File operations are scoped to an application-specific directory under `From: Other Applications`. Uploads use a multi-step flow: precreate, upload file chunks, then finalize/create the file. See the official documentation for exact parameters and current endpoints.

## Important architecture

MODCODE currently uses GitHub Pages, which is static hosting. It must not store TeraBox `client_secret`, `private_secret`, or refresh/access tokens in frontend JavaScript or public GitHub files. A backend service is required to exchange OAuth codes, refresh tokens, and proxy authenticated file operations. The backend should store credentials/tokens in server-side secrets and use HTTPS.

## Current status

- TeraBox official API exists, but application credentials must be requested from TeraBox first.
- No TeraBox credentials or OAuth redirect configuration are present in this repository.
- The current Studio still contains Firebase Storage upload code. It is not yet connected to TeraBox.
- Do not use unofficial cookie/NDUS-based scripts for a public multi-user website: they are brittle, expose account session secrets, and are not the official Open Platform flow.

## Next implementation steps after API access is approved

1. Deploy a small backend (for example, a Cloudflare Worker) and configure TeraBox OAuth secrets as backend environment secrets.
2. Add a TeraBox authorization/connect button to MODCODE Studio.
3. Implement server-side OAuth code exchange and token refresh.
4. Add per-user token storage with access controls; never return app secrets to the browser.
5. Implement list, upload, download, and delete using official Open Platform endpoints.
6. Keep MODCODE user authentication separate from each user's TeraBox authorization and show clear disconnect/revoke controls.
7. Test with a private test account before opening the feature publicly.

## Official references

- TeraBox integration overview: https://www.terabox.com/integrations
- Official integration documentation: https://www.terabox.com/integrations/docs?lang=en
- TeraBox Terms of Service: https://www.terabox.com/terms/duty
