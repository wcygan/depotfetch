# depotfetch

Downloads files from Valve's servers without Steam or an account. One small program, written in
[Blood](https://github.com/anomalyco/blood).

```sh
depotfetch info 730                                  # what does this app have?
depotfetch list 730 -d 2347770 'game/csgo/maps/*'    # which files?
depotfetch get 730 -d 2347770 -o cs2 'game/csgo/maps/de_*.vpk'
```

Run the same `get` again to resume an interrupted download, repair damaged files or update to the
newest version. Only the missing parts are downloaded.

It signs in anonymously, so it can fetch only what Valve offers to everyone, such as
Counter-Strike 2 and dedicated servers. Games you have to own are refused.

## Build

Needs Blood 0.0.25 and Clang 16 or newer.

```sh
blood test
blood build depotfetch.cli.main -o depotfetch
```

## As a library

`lib/` is the downloader without the command line. It can also fetch just the parts of a file
that hold the bytes you need.

```blood
let depot = depotfetch.Depot.open(depotfetch.Source { app: 730, depot: 2347770 })?
let parts: Vec<depotfetch.Part> = []
if depot.file_index("game/csgo/pak01_dir.vpk") is .Some(i) { depot.parts_in_range(i, 0, 1024, mut parts) }
let plan = depot.plan_parts(parts, "cs2", 8)?
depot.run(plan, 8, cancel) { received => show(received, plan.missing) }?
```

`depotfetch.Valve` is the same thing as a service, so your tests can run without a network.

## Good to know

- Every downloaded part is checked against the SHA-1 in Valve's file list before it's written.
- That file list arrives over Blood's own TLS, which is early and has not been audited.
- Updating doesn't delete files that a newer version dropped, and symbolic links are skipped.
- Tested on Apple silicon Macs only.

Not affiliated with Valve. The message formats come from the public-domain definitions in
[SteamDatabase/Protobufs](https://github.com/SteamDatabase/Protobufs).
