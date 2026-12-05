# hub-registry

`registry.json` is the list of apps that [Hub](https://github.com/matejgerek/hub) installs and updates. Hub reads it from
https://raw.githubusercontent.com/matejgerek/hub-registry/main/registry.json.

It holds only pointers and trust: each app's id, the URL of its manifest, and the signer it must be signed by. Versions, descriptions and downloads come from each app's `manifest.json` on its GitHub Releases. The format is [`hub-registry-1.schema.json`](https://github.com/matejgerek/hub/blob/main/schema/hub-registry-1.schema.json).

## Adding or removing an app

To add an app, first give it a release (see [Adding an app](https://github.com/matejgerek/hub#adding-an-app)). Then add one entry to `apps`:

```json
{ "id": "<bundle id>", "manifest": "https://github.com/matejgerek/<repo>/releases/latest/download/manifest.json", "signer": "personal" }
```

To remove an app, delete its entry. Installed copies keep working, but Hub stops updating them and offers to uninstall them.

## Why the signer pin lives here

`signers` maps a name to the macOS code requirement every app must satisfy. It deliberately lives in this repo, apart from the app code and the release artifacts. Replacing a zip on a release is therefore not enough to get code onto a Mac: it would also need a matching signature. If you change a signer, Hub asks for confirmation before it updates any installed app.
