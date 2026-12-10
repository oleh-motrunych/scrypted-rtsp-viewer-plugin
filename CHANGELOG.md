# Changelog

## 0.1.9

- Update the Scrypted SDK from 0.5.61 to 0.5.70 and remove the local CommonJS loader workaround now fixed upstream.
- Use the SDK's own `terser-webpack-plugin` dependency and retain the ZIP and Rollup minifier security overrides.
- Update the bundled hls.js player from 1.7.4 to 1.7.5.
- Refresh Node.js 22 typings.
- Update transitive build dependencies to fix advisories in `minimatch` ([GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w)), `terser` ([GHSA-6jpm-p5cq-9q44](https://github.com/advisories/GHSA-6jpm-p5cq-9q44)), and `ws` ([GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)).
- Update the release workflow's pinned `actions/setup-node` to [v7.2.0](https://github.com/actions/setup-node/releases/tag/v7.2.0), which includes dependency and token handling fixes.

## 0.1.8 — 2026-11-19

- Update the Scrypted SDK from 0.5.59 to 0.5.61.
- Fix security advisories in build and packaging dependencies: ZIP handling (`adm-zip`), JavaScript serialization (`serialize-javascript`), and file-pattern matching (`glob` and `minimatch`).
- Use a compatible patched Rollup minifier and refresh the SDK's file-cleanup dependency.

Camera playback, stream selection, settings, and the bundled hls.js version remain unchanged. No settings migration is required.
