# This Fork

`lantern-eight/prismarine-item` is a fork of [PrismarineJS/prismarine-item](https://github.com/PrismarineJS/prismarine-item)
kept for the [Mindcraft-CE Fair-Play Integration Fork](https://github.com/lantern-eight/mindcraft-ce), a Minecraft AI
player for Java and Bedrock Edition. It carries work that isn't in an upstream release yet: the item component
hashes a Minecraft 26.4 inventory click has to send. Mindcraft installs it from a tag of the `integration` branch.

It is built on upstream `master` at `2b148a3`, not on the last release, 1.18.0, because the 26.4 pull request
starts there. Master has two changes since that release, both for 1.20.5 and later: `item.nbt` is the
`custom_data` component (#185), and `customName` and `customLore` are the JSON strings they were before 1.20.5,
not NBT (#189). The `version` in `package.json` stays upstream's, 1.18.0. Nothing of ours is on this fork.

## Branches

| Branch | What it is |
|---|---|
| `master` | Upstream's `master`, exactly. Never committed to |
| `integration` | Upstream plus everything below, for both editions. Mindcraft pins its tags. Changes come in by merge only |
| `fix/<name>` | One fix of ours, cut from upstream `master`, offered upstream as a pull request. None yet |

## Changes on `integration`

| Change | From | Upstream | Edition | Leaves when |
|---|---|---|---|---|
| Upstream `master` past the 1.18.0 release: `item.nbt` from `custom_data` and the name and lore as JSON strings, on 1.20.5 and later | Upstream commits `ce6b882..2b148a3`, not released | Merged upstream | Java | A release after 1.18.0 |
| `Item.toHashedNotch`: a slot as a 1.21.5+ click sends it, the item, its count and a CRC32C hash of each changed component, made the way the game encodes each one and with the registry entries the server sent. On 26.4 two stacks are equal only if their components are too. The Bedrock zombie spawn egg tests use the id the data has | @NextdoorPsycho's PR, head `fceda3b` | [#193](https://github.com/PrismarineJS/prismarine-item/pull/193) open | Java | A release has #193 |

#193 also changes how two items' NBT is compared on every version, from their JSON text to a deep comparison: the
same answer, except that the order of keys no longer matters and a long value no longer throws. It adds `protodef`
as a dependency. Its `package.json` installs minecraft-data and minecraft-protocol for the tests from the author's
own forks (`VolmitSoftware/...`, in `devDependencies` and `overrides`); that is the pull request's, left as it is,
and none of it reaches a project that installs this fork.

## Releases

| Tag | Date | What changed |
|---|---|---|
| `v1.18.0-int.1` | 2026-12-21 | First tag of `integration`: upstream `master` (`2b148a3`: release 1.18.0, then #185 and #189) with #193, the component hashes a Minecraft 26.4 click sends |

## Working Here

- **Remotes:** `origin` is this fork, `upstream` is PrismarineJS/prismarine-item.
- **Upstream moved:** `git fetch upstream`, `git push origin upstream/master:master`, then merge `master` (or the
  new release tag) into `integration`. A row upstream has merged is marked "merged upstream" and taken out at the
  next tag.
- **A new fix:** branch `fix/<name>` from `upstream/master` with a test, then `git merge --no-ff fix/<name>` into
  `integration` and add its row here in the same merge. Offer it upstream once a Mindcraft release has it.
- **Someone else's pull request:** `git fetch upstream pull/<n>/head:pr/<n>`, merge `pr/<n>` into `integration`,
  add a row naming the head commit taken. If the pull request moves on, merge its new head.
- **Release:** tag the `integration` tip `v<package version>-int.<n>` (annotated, never moved; `<n>` starts at 1 for each upstream version and counts up), add a row
  under Releases, push the branch and the tag, then point Mindcraft's `package.json` at the tag.
- **Testing:** `npm install`, then `npm test` (`standard`, then mocha). Everything runs offline. As the pull
  request installs it (the author's 26.4 data): 250 passing, and 250 too with this project's forks of
  minecraft-data and prismarine-registry copied into `node_modules`. `components26.test.js`,
  `components26-oracle.test.js` and `longNbt.test.js` need 26.4's data and stop the whole run without it. Before
  the pull request, on upstream `master`: 126 passing and 2 failing, the Bedrock zombie spawn egg tests it corrects.
- **Mindcraft patches this package** (`patches/prismarine-item+1.18.0.patch`, Mindcraft-CE's, on the `enchants`
  getter). It is made by line number, so it is made again when `index.js` moves.

The system across all the forks is described in Mindcraft's `docs/library-forks.md`.
