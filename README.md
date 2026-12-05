# Gang

> Every job has its specialist. *(working tagline)*

A Claude Code plugin marketplace. Each plugin is a member of the gang, named for the job it does. Every member installs alone, works alone, and gets richer when other members are around.

**Status:** foundation. No member has shipped yet.

## Principles

- **Stands alone.** No member depends on another. The one exception is `boss`, the bundle.
- **No engine.** Each member owns its own hooks, data and command-line tool.
- **Contracts, not internals.** A member publishes a small CLI at `~/.gang/bin/<member>.js`. Others call it only if it is there; if not, the step is skipped and says so.
- **One job per file.** Storage, ranking, identity, settings and each command live in their own modules. Hook scripts stay thin adapters.
- **One member at a time.** Each member is built, tested and released before the next one starts.
- **Your data stays home.** Everything lives under `~/.gang/`, starting empty.

## The roster

| Member | Job | Name |
|---|---|---|
| `archivist` | Remembers what the team learned, hands it to a teammate, knows who wrote what | settled |
| `messenger` | Writes prompts that land, shapes big scopes, briefs agents that cannot ask back | working |
| `security-officer` | Blocks leaked secrets, flags injected content, tracks audit findings | settled |
| `fixer` | Sets up the toolbox and itemizes what fills the context window | working |
| `mentor` | Onboards anyone: evidence-cited docs, an architecture map, study material | settled |
| `spy` | Brings in verified outside knowledge: research, documents, markets, translations | working |
| `inside-man` | Documents the business, then specifies what comes next | working |
| `analyst` | Elicits requirements, analyses data, writes the executive version | settled |
| `designer` | Makes published pages checkable: layout, diagrams, palette, contrast | settled |
| `buddy` | Talks through `@mention` comments in the code | settled |
| `driver` | Turns a finished change into a commit, a branch and a PR | working |
| `boss` | The one to install: pulls in every member, plus `start`, `wrap`, `sitrep` | settled |

Working names can still change before their member ships.

## Install

Nothing to install yet. Once the first member ships:

```
/plugin marketplace add MohammedMoataz/gang
/plugin install <member>@gang
```

## Brand

Palette: `#cad2c5` pale sage · `#84a98c` sage · `#52796f` green · `#354f52` slate · `#2f3e46` charcoal. Logo: to be picked.

## Roadmap

1. **Design doc.** Settle the open decisions: first member, shared-code strategy, language, release machinery, license.
2. **Skeleton.** Marketplace manifest, `brand/`, plugin template, manifest checker.
3. **First member.** Built, tested, released, installed.
4. **The rest**, one release each.
5. **`boss`**, once the members it needs exist.

## License

To be decided.
