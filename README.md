# Export comptable

The `accounting-export` plugin of [GuestFlow](https://github.com/adn-dev-adrien/guestFlow). It does not run on its own: GuestFlow lays
`server/` and `manifest.json` in `server/src/plugins/accounting-export/`, and `client/` in `client/src/plugins/accounting-export/`.

## Work on it

```
npm test                                                       # this repository alone, in the core of the latest GuestFlow release
```

`npm test` needs no GuestFlow checkout; run it before a pull request is merged. For a core not released yet, from a checkout of GuestFlow:
`npm run plugin:test -- <this clone>`.

From a checkout of GuestFlow, with this repository cloned beside it:

```
node scripts/fetch-plugins.mjs --local accounting-export=<this clone>        # try the clone in GuestFlow
node scripts/publish-plugin.mjs prepare accounting-export --repo <this clone>  # apply versions.d/ to manifest.json
node scripts/publish-plugin.mjs check accounting-export --repo <this clone>    # test it in the released GuestFlow and in this one
node scripts/publish-plugin.mjs publish accounting-export --repo <this clone> --key <file>
```

Edit this clone, not the laid copy. A change comes with a note `versions.d/accounting-export--<added|changed|fixed|removed>--<slug>.md`: French
bullets, shown to the operator when they update. The version is set by `prepare`, never by hand.

Specs: [specs/INDEX.md](specs/INDEX.md). A change that moves a behaviour updates its spec here, in the same pull request.

Specification: `specs/plugins/plugin-repositories.md` in GuestFlow. The history before the first commit is there too.

Licence: source available, all rights reserved ([LICENSE](LICENSE)).
