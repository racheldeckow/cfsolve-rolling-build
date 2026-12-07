# cfsolve-rolling-build

Automated rolling Linux `x86_64` release builder tracking upstream [`chris124567/cfsolve`](https://github.com/chris124567/cfsolve).

- Checks upstream `master` HEAD every 6 hours (`13 */6 * * *`).
- Only runs `cargo build --release --bins` when the upstream commit SHA changes (or `workflow_dispatch` with `force=true`).
- Publishes a versioned GitHub Release (`build-<short_sha>`, marked `latest`) containing:
  - `cfsolve-linux-x86_64.tar.gz` (`bin/{cfsolve,challenge,capture-proxy}`, `profiles/`, `manifest.json`)
  - `manifest.json`
  - `SHA256SUMS.txt`
