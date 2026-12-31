# cactus-needle 0.3.0 (vendored subset)

From the npm package [`cactus-needle`](https://www.npmjs.com/package/cactus-needle) 0.3.0
(Apache-2.0, see `LICENSE` and `NOTICE`): the modules `createWhistle()` needs, plus the WASM engine.

Changes from the package: `dist/` is renamed `lib/` (the repo ignores `dist/`), and
the `sourceMappingURL` comments are removed. The Whistle weights are not here: the browser
downloads them from Hugging Face (pinned revision and SHA-256 in `lib/vendor/manifest.js`).
