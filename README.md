# claude-marketplace

A Claude Code plugin marketplace.

## Plugins

| Plugin | Description |
| --- | --- |
| [java-spring](plugins/java-spring) | Skills and review agents for Java and Spring development |

### java-spring skills

| Skill | Purpose |
| --- | --- |
| `java-code-placement` | No new utility classes or public constants: where the logic or value belongs instead (owning type, bean, enum, record, properties) |
| `java-spring-conventions` | Java / Spring Boot coding conventions: injection, Lombok, validation, logging, exceptions, `var`, MapStruct, records vs POJOs, Temporal |
| `java-test-generator` | Generate unit tests for a class: Mockito, AssertJ, parameterized tests |
| `java-unit-tests` | JUnit 5 + Mockito + AssertJ conventions; self-describing test names, no `@DisplayName` |
| `mapstruct-generator` | Generate MapStruct mappers with named qualifiers, custom mappings, and null handling |
| `spring-data-querydsl` | Repositories on a QueryDSL base, `*Specification` conditions, soft delete, native SQL in `*Sql` classes, JSON columns |
| `db-job-queue` | PostgreSQL job queues: `SKIP LOCKED` claims, stale recovery, release limits, workers and pollers, transaction pitfalls |
| `spring-integration-tests` | `integrationTest` source set, Testcontainers PostgreSQL, testing real SQL and migrations, standalone MockMvc, `Clock.fixed` |
| `spring-boot-configuration` | `@ConfigurationProperties` as records, record vs POJO guide, env-var defaults, injected `Clock`, rerunnable SQL migrations |
| `java-review` | Multi-agent review of a branch, diff range or OpenSpec change: runs the reviewer agents below in parallel, then a verifier that discards false positives |

### java-spring agents

Used by `java-review`; each can also be launched on its own, e.g. `java-spring:java-security-reviewer`.

| Agent | Reviews |
| --- | --- |
| `java-senior-reviewer` | Correctness, spec conformance, error handling, design, the project's `CLAUDE.md` rules |
| `java-test-reviewer` | Whether the tests would catch a regression; runs the unit tests (and integration tests when Docker is available) |
| `java-concurrency-perf-reviewer` | Thread safety, job-queue claiming, scheduler overlap, N+1 and other performance defects |
| `java-security-reviewer` | Injection, XSS, authz/IDOR, secrets, XXE/deserialization, new dependencies |
| `review-verifier` | Checks every finding against the code and marks it CONFIRMED, PLAUSIBLE or REJECTED |

The agents read project-specific rules from the project's own `CLAUDE.md` (database, migration naming,
configuration layout, test source sets). Accepted false positives go in an optional
`.claude/review-exceptions.md` in the project, one line per exception:

```markdown
# Review exceptions

- `application*.properties`: explanatory comments above properties are required here.
```

## Install

Each step works as a slash command inside Claude Code or as a `claude` CLI command in your shell.

### 1. Add the marketplace

```bash
/plugin marketplace add rainmore/claude-marketplace                          # GitHub
/plugin marketplace add https://github.com/rainmore/claude-marketplace.git  # git URL
/plugin marketplace add /path/to/claude-marketplace                          # local clone
```

Shell equivalent: `claude plugin marketplace add rainmore/claude-marketplace`.

The repository is `claude-marketplace`, but the marketplace registers as **`rainmore-marketplace`**
(the `name` in `.claude-plugin/marketplace.json`; names starting with `claude-` are reserved for
official marketplaces). The commands below use that name.

### 2. Install the plugin

```bash
/plugin install java-spring@rainmore-marketplace
```

Shell equivalent: `claude plugin install java-spring@rainmore-marketplace --scope user`.

| Scope | Applies to | Use when |
| --- | --- | --- |
| `user` (default) | you, in every project | you want the skills everywhere |
| `project` | everyone working in this repo (written to `.claude/settings.json`) | the team should share the plugin |
| `local` | you, in this repo only (not committed) | trying it out in one project |

### 3. Check it

```bash
/plugin                     # Installed tab shows java-spring and its version
claude plugin list          # same, from the shell
```

Skills from the plugin are namespaced, e.g. `java-spring:java-unit-tests`. Claude loads them on its
own when a task matches a skill's description, and you can also invoke one by name.

If you previously copied any of these skills into `~/.claude/skills/` or a project's
`.claude/skills/`, delete those copies. Otherwise Claude sees two versions of the same skill.

### Team setup

To have everyone working in a repo pick up the marketplace, commit this to that repo's
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "rainmore-marketplace": {
      "source": { "source": "github", "repo": "rainmore/claude-marketplace" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "java-spring@rainmore-marketplace": true
  }
}
```

Each member must accept the folder's workspace trust prompt before the marketplace is registered,
and then install the plugin once:

```bash
claude plugin install java-spring@rainmore-marketplace --scope project
```

## Keeping the plugin up to date

Claude Code decides whether a newer version exists from the `version` in
`plugins/java-spring/.claude-plugin/plugin.json`. A change only reaches users once that version is
bumped (see [Releasing](#releasing-a-new-version)).

### Automatically

Turn on auto-update for this marketplace. It is **off by default** for third-party marketplaces.

- **In Claude Code:** run `/plugin`, open **Marketplaces**, select `rainmore-marketplace`, and enable
  auto-update.
- **For a team:** set `"autoUpdate": true` on the marketplace entry, as in [Team setup](#team-setup).

When an update is installed, Claude Code shows a notice. Run `/reload-plugins` or start a new
session to use it.

### Manually

```bash
claude plugin marketplace update rainmore-marketplace   # fetch the latest catalog
claude plugin update java-spring@rainmore-marketplace   # install the newer version
```

Then run `/reload-plugins` or restart Claude Code. `claude plugin list` shows which version is
installed.

### Staying on a fixed release

To stay on a tagged release instead of following `main`, add the marketplace at that tag:

```bash
/plugin marketplace add rainmore/claude-marketplace#1.1.0
```

A pinned marketplace never sees a later release: `marketplace update` and auto-update only re-read
the pinned tag. To move to a later release, add the marketplace again at the new tag, then update
the plugin:

```bash
claude plugin marketplace add 'rainmore/claude-marketplace#<version>'   # re-points the existing entry
claude plugin update java-spring@rainmore-marketplace
```

There is no need to remove the marketplace first: adding it again moves the pin and keeps the
installed plugins. The pin is recorded under `extraKnownMarketplaces` in `~/.claude/settings.json`,
and `claude plugin marketplace list` shows which tag you are on.

### Uninstall

```bash
claude plugin uninstall java-spring@rainmore-marketplace
claude plugin marketplace remove rainmore-marketplace
```

## Releasing a new version

Every plugin in this marketplace shares one version, which is also the marketplace's
`metadata.version`. A release bumps all of them together, even plugins that did not change, and is
tagged once for the whole repository with the bare version, e.g. `0.1.0` (no `v` prefix). There are no per-plugin tags.

1. Make the skill changes.
2. Bump `version` to the same new value in **every** place:
   - `metadata.version` in `.claude-plugin/marketplace.json`
   - each plugin entry in `.claude-plugin/marketplace.json`
   - each `plugins/<plugin>/.claude-plugin/plugin.json`

   Use a patch bump for wording fixes, a minor bump for a new or changed skill, and a major bump
   when a rule is reversed.
3. Check that the versions match, and validate:
   ```bash
   grep -rhoE '"version": *"[^"]+"' .claude-plugin plugins/*/.claude-plugin | sort -u   # must print one line
   claude plugin validate .
   ```
4. Commit, then tag: `git tag -a <version> -m "Release <version>"`, e.g. `git tag -a 0.1.0 -m "Release 0.1.0"`.
5. Push the commit and the tag: `git push --follow-tags`.

Users who follow `main` with auto-update get the new version automatically, and everyone else
following `main` runs the [manual update](#manually). Users pinned to a tag, including you if you
installed from a tag, re-pin to the new tag as described in
[Staying on a fixed release](#staying-on-a-fixed-release); nothing else reaches them.

## Layout

```
.claude-plugin/marketplace.json        # marketplace catalog
plugins/
  java-spring/
    .claude-plugin/plugin.json         # plugin manifest
    agents/<agent-name>.md             # subagents, namespaced java-spring:<agent-name>
    skills/
      <skill-name>/SKILL.md            # one directory per skill
```

## Adding a skill to java-spring

1. Create `plugins/java-spring/skills/<skill-name>/SKILL.md` with `name` and `description`
   frontmatter. The description decides when Claude loads the skill, so state what it covers, when
   to use it, and its one rule that must not be broken.
2. Add the skill to the table at the top of this README.
3. Release it as described in [Releasing a new version](#releasing-a-new-version).

## Adding an agent to java-spring

1. Create `plugins/java-spring/agents/<agent-name>.md` with `name`, `description`, `tools` and
   `model` frontmatter, followed by the agent's instructions. Plugin agents cannot use `hooks`,
   `mcpServers` or `permissionMode`.
2. Keep project-specific facts out of the agent: have it read the project's `CLAUDE.md`, its build
   files and, if present, `.claude/review-exceptions.md`.
3. Refer to it by its namespaced name, `java-spring:<agent-name>`, from skills such as `java-review`.
4. Add the agent to the agents table at the top of this README, and release.
