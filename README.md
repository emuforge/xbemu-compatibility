# xbemu compatibility

Reports of what Xbox titles do on [xbemu](https://github.com/emuforge/xbemu),
made by its users' compatibility labs, and the settings of the site made
from them, <https://compatibility.xbemu.org>.

| Path | What |
|---|---|
| `reports/<title id>/*.json` | one report each: a title, a build, a kind of host |
| `site.json` | what the site says of the emulator |

The lab, the report format and the site's generator are in the xbemu
repository (`apps/xbemu-lab` and `crates/forge-lab`), so what the lab writes
and what the site accepts are the same code.

## Sending reports

You need your own backups of discs you own. An AI agent is optional:
unattended sweeps use none.

1. Build the lab from a commit that is in the xbemu repository, with no
   local changes. The
   [lab's guide](https://github.com/emuforge/xbemu/tree/main/apps/xbemu-lab)
   has the commands. An agent that reads skills finds one in the checkout
   (`compat-lab`).
2. Run titles: `xbemu-lab sweep` for a collection, `xbemu-lab serve` to
   drive one.
3. In a checkout of your fork of this repository, run
   `xbemu-lab export reports`.
4. Read the new files, then open a pull request with them and nothing else.

Never send game data, savestates, pictures, logs or the lab's own folder.

## What a report claims

A stage needs its evidence, and a report without it is refused. An
unattended run never says more than `picture`. `responds` needs a
measurement that input changes what the title shows. `in-game` also needs an
agent or a person who saw the game, and `playable` a person who played it.

A valid report is well formed and has the evidence its stage needs. It is
still its sender's word: nobody runs the title again to check it.
