# Clock

A QOS desktop app: the runtime clock and a stopwatch with laps.

It is an ordinary QOS SDK project (see QOS `docs/2026-12-18-REAL-APPS.md`):
it builds with the installed SDK alone and imports only the public
`qos/desktop` API.

```sh
qos build                                   # build/clock.qa
qos disk create data/test.disk              # once
qos disk add data/test.disk build/clock.qa  # installs /apps/clock.qa
qos run data/test.disk
```

Keys: SPACE starts and stops the stopwatch, L takes a lap, BACKSPACE resets,
R reads the clock now.

## Scripting

Scripts around this project (build, test, release and other tooling) are written in [Sol](https://github.com/hyperswine/fprisc), the scripting language of the FP-RISC toolchain, and run with `sol script.sol`. Write new scripts in Sol only: no new Bash or Python scripts.
