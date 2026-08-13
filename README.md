# DJZerg Releases

This repository is the public distribution and updater trust boundary for the
native DJZerg desktop application. The first public-boundary release supports
Apple Silicon (`darwin-aarch64`) only. Private source remains in
**Epoch-ML/zerg**; this repository holds validated release requests, public
artifacts, independent channel updater public keys, and GitHub Pages feeds.

## Release flow

1. A protected **djzerg-v\*** or **djzerg-preview-v\*** source tag emits one
   deterministic JSON request artifact. Its timestamp is the canonical UTC
   rendering of the source commit timestamp. The source workflow has no public
   checkout, credential, or cross-repository write authority; its only
   environment is the secret-free **djzerg-release-request** boundary.
2. A human submits and merges a pull request that adds only
   **requests/&lt;tag&gt;.json** as a single-parent commit, then creates the
   protected public tag at that exact request-addition commit. The public
   workflow is manually dispatched from **main** with the request path. It
   requires the remote tag to exist and peel to the request commit before it
   enters a build environment, then checks out the exact private source SHA and
   matching source tag and compares both channel updater keys as canonical
   trimmed base64 text
   with the independent roots under [keys](keys/).
3. Source tests and audits run before any signing credentials are exposed. The
   source Tauri configuration and release resources are checked, and
   its macOS entitlement file must match the canonical public file under
   [macos](macos/) byte for byte. The app is compiled with no updater or Apple
   secrets and packaged as a bounded, link-free source stage.
4. A fresh macOS job checks out only this public repository, validates and
   extracts the source archive with path, type, entry-count, compressed-size,
   and uncompressed-size limits, and never executes its payload. Preview apps
   are ad-hoc signed. Stable apps receive Developer ID signing, notarization,
   and stapling only after hostile-input validation. Only the outer application
   signature receives the canonical audio entitlements, and both the
   signing job and fresh signed-app smoke verify their exact semantic contents.
   Temporary credentials are deleted even after failure.
5. A separate Ubuntu job checks out only this public repository, downloads the
   finished app archive, and exposes the updater private key to a single Tauri
   signer command. Private source and the updater key never coexist.
6. The publisher creates a draft GitHub Release, uploads only missing assets,
   verifies exact names and bytes, and publishes it. A retry resumes only when
   release metadata, tag target, asset set, and every existing byte match. This
   job has release-write authority but no feed deploy credential.
7. After public release bytes compare exactly, a fresh read-only job enters the
   **djzerg-feed** environment. It revalidates the immutable request, tag, and
   signed feed inputs before committing only the channel feed to
   **release-data**. A deterministic generic artifact is uploaded, and a custom
   OIDC deployment client calls the GitHub Pages Deployments API without an
   action that reconfigures the site or cancels a recoverable queue. The
   workflow then compares the live HTTPS manifest. The feed is published last
   and cannot move to an older semantic version.

Canonical updater endpoints (a channel exists only after its first promotion):

- Stable: https://epoch-ml.github.io/djzerg-releases/stable/latest.json
- Preview: https://epoch-ml.github.io/djzerg-releases/preview/latest.json
- Immutable metadata: CHANNEL/releases/VERSION.json

### Pages branch topology

Before the first release, cutover may contain only the root `.nojekyll` and `index.html` files.
Each `preview` or `stable` subtree is optional; if present, must contain `latest.json` plus at least one matching `releases/VERSION.json`, with the channel and immutable-version naming rules enforced together.
Live preflight requires at least one complete channel subtree, while each
promotion separately proves and advances only its selected channel. A
preview-first launch therefore does not require fake stable feed bytes.

The preflight accepts only the exact root topology: normal `100644` blobs and
`040000` trees, paths of at most 512 characters, at most 4,096 entries, at most
1 MiB per file, and at most 64 MiB in aggregate. `.nojekyll` must be empty;
every other tracked blob must be non-empty. Copies under `site/`, legacy root
feed names, links, special entries, partial channel groups, and unrelated files
fail closed.

The custom OIDC deployment client calls the GitHub Pages Deployments API with
the exact generic artifact ID and workflow run commit. It does not cancel a queued deployment
when the local 30-minute wait expires, so an idempotent retry can observe the
same deployment; terminal failure and permission states fail immediately. The
final gate downloads the promoted release payload separately and compares the
selected live `latest.json` bytes over HTTPS.

The first public-boundary build establishes the updater roots. Installations
that do not embed the matching channel root require one manual installation;
automatic preview or stable updates begin between releases from this boundary.

## Repository configuration

Repository-wide Actions secrets: **none**.

Build and Apple environments:

- **djzerg-preview-build** contains only **ZERG_SOURCE_DEPLOY_KEY**, the read-only
  deploy key for Epoch-ML/zerg.
- **djzerg-stable-build** contains only **ZERG_SOURCE_DEPLOY_KEY**.
- **djzerg-apple-preview** contains no secrets.
- **djzerg-apple-stable** contains:
  - **DJZERG_APPLE_CERTIFICATE**
  - **DJZERG_APPLE_CERTIFICATE_PASSWORD**
  - **DJZERG_APPLE_SIGNING_IDENTITY**
  - **DJZERG_APPLE_API_ISSUER**
  - **DJZERG_APPLE_API_KEY_ID**
  - **DJZERG_APPLE_API_PRIVATE_KEY**

Updater environments:

- **djzerg-preview-updater** contains:
  - **DJZERG_PREVIEW_TAURI_SIGNING_PRIVATE_KEY**
  - **DJZERG_PREVIEW_TAURI_SIGNING_PRIVATE_KEY_PASSWORD**
- **djzerg-stable-updater** contains:
  - **DJZERG_STABLE_TAURI_SIGNING_PRIVATE_KEY**
  - **DJZERG_STABLE_TAURI_SIGNING_PRIVATE_KEY_PASSWORD**
- **djzerg-feed** contains only **DJZERG_FEED_DEPLOY_KEY**, scoped to publishing the
  protected **release-data** branch.

Deploy-key identities are pinned by title and SHA-256 fingerprint:

- **DJZerg releases source checkout 2026** — `SHA256:FOISedWYPY7buve4jOiaWSAXrD7v5yBtMoD1vcOxMcc`
- **DJZerg release feed writer 2026** — `SHA256:xEb62Es/XgDyEer0bVIKZvETmCGL01dJqi+TZVSpZWA`

No build environment contains Apple or updater private keys. No Apple or
updater environment contains a source key, and neither signer can write the
feed. The GitHub Release publisher and feed promoter also run on separate
hosts: the publisher never enters **djzerg-feed**, and the feed promoter has only
`contents: read` plus the branch-scoped deploy key.

Preview and stable applications embed distinct updater roots:

- [keys/djzerg-preview-updater.pubkey](keys/djzerg-preview-updater.pubkey), key ID
  **200B3528E5F5318F**
- [keys/djzerg-stable-updater.pubkey](keys/djzerg-stable-updater.pubkey), key ID
  **10D6D1D8A8D5E580**

The stable feed can therefore never accept an archive signed by the preview
identity, even if an ad-hoc preview app is otherwise valid.

The private source repository has no credential-bearing desktop-release
environment, public repository deploy key, or repository-wide release secret.
Its secret-free **djzerg-release-request** environment accepts only protected
**djzerg-v\*** and **djzerg-preview-v\*** tags. Its tag workflow only uploads
the deterministic request artifact for human review.

Both channel build and updater environments, plus the stable Apple environment,
require a human reviewer. Keep these controls enabled:

- Actions may write release contents only from the trusted workflow.
- Preview and stable build/updater environments, and stable Apple signing, have
  required reviewers. The secret-free preview Apple environment does not.
- Release and source tags cannot be updated or deleted.
- Only the owning humans may create **djzerg-v\*** and **djzerg-preview-v\*** public
  tags; Actions and deploy keys cannot bypass those tag rules.
- Immutable Releases is enabled.
- Main requires a pull request; only the owning human may bypass that rule.
- Main and release-data reject force pushes and deletion.
- GitHub Pages receives one deterministic `github-pages` generic artifact and
  deploys it through the bounded custom OIDC client; no configuration or
  deployment action can mutate or cancel the flow implicitly.

The public release request commit is itself immutable: its entire change is one
added request file. Manual retries resolve that original addition commit,
recheck the file bytes, and repeatedly verify the pre-existing public tag at
that commit. `gh release create --verify-tag` may create only the GitHub Release
record; the workflow never creates, moves, or pushes the tag.

Apple Developer ID, notarization API, and updater private keys must come from
the owning human/team accounts. Never commit, print, or transfer private key
material through release artifacts.

## Local verification

    npm ci
    npm audit --audit-level=moderate
    npm test
    npm run test:mutation:collect
    npm run test:mutation:payload
    npm run test:mutation:request
    npm run test:mutation:signing
    actionlint .github/workflows/release.yml

Generated mutation and dependency directories are ignored.
