# Spellbound Store

Apps for watches that run [SpellboundOS](https://github.com/Lwb89dev/SpellboundOS), published on Nostr with the
same events as [Zapstore](https://zapstore.dev) (NIP-82) and checked by the watch
itself. No store owner, no account, **no Google dependencies**.

**Web page:** https://lwb89dev.github.io/SpellboundStore/

**Status:** in preparation. The format, the rules and the examples are here; the
store screen in the phone app is still being written, so no app can be installed
from a relay yet. The `spellbound` tool these pages mention is built from
SpellboundOS, where the version with the `apps` command is not published yet.

| Path | What |
| --- | --- |
| [`WATCH_APPS.md`](WATCH_APPS.md) | The reference: package, rules, sandbox, publishing |
| [`skills/spellbound-watch-app/`](skills/spellbound-watch-app/SKILL.md) | Instructions for a coding agent that builds an app |
| [`sdk/`](sdk/spellbound.h) | Every function an app can call, the build script, two examples |
| `index.html`, `site/` | The web page; it loads nothing from other sites |

`sdk/`, `skills/` and `WATCH_APPS.md` are copies: SpellboundOS is where they are
developed.

MIT licence. Inter is under the [SIL Open Font License](site/OFL-Inter.txt). An
independent project, not affiliated with Google.
