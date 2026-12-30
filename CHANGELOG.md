# Changelog

> Written by Claude.

This repo uses [semantic versioning](https://semver.org). The version number lives in `.claude-plugin/plugin.json`. Claude Code uses it to decide when installed users get an update, so bump it with every change that reaches a skill. Each release has a git tag, for example `v1.1.0`, and a GitHub release with the same body as its entry here.

## 1.5.2 – 2026-12-30

> AI generated.

The install command adds the website's MCP server as `johnnydecimal`. Before, the name was `jd`. If you already have the server as `jd`, you do not have to change it.

### Changes

- The install command in the README and in the jdex skill is `claude mcp add --transport http johnnydecimal https://johnnydecimal.com/mcp`.
- The skills identify the server by its address, `https://johnnydecimal.com/mcp`, and not by its name. The jdex skill can also identify it by its tool `get_account`.

## 1.5.1 – 2026-11-28

> AI generated.

The MCP server renamed two tools, and the jdex skill uses the new names. Update the skills to match the server.

### Changes

- `install_cli` is now `get_cli_install_instructions`, and `install_system` is now `get_install_instructions`. Both tools return instructions and change nothing, and the new names say so.

## 1.5.0 – 2026-11-07

> AI generated. Reviewed by Johnny.

The jdex skill reads version 2 of the configuration file, which JD CLI 5.0 writes, and a JDex in Bear. Update the skills when you update the CLI to 5.0.

### Features

- The jdex skill reads a JDex in Bear, from its tags. It uses the Bear MCP tools, or `bearcli`.

### Changes

- The jdex skill reads `jdex` as an object, with `app` and `path`. If the configuration file is version 1, the skill runs `jd`, which changes the file to version 2.

## 1.4.3 – 2026-10-24

> AI generated. Reviewed by Johnny.

This release changes only the plugin's homepage. Nothing changes
in the skills, and you do not have to do anything.

### Changes

- The plugin's homepage is
  `johnnydecimal.com/documentation/agent-skills`. Before, it was
  `johnnydecimal.com/jdhq/agent-skills`.

## 1.4.2 – 2026-10-24

> AI generated. Reviewed by Johnny.

The jdex skill no longer tells your agent to turn beta on. JD CLI
4.2.0 runs `jd new` and `jd move` with beta off.

### Changes

- If jd says beta is off, your agent says that the CLI is older
  than 4.2.0, and asks before it updates the CLI. Before, the agent
  asked to run `jd beta on`.

## 1.4.1 – 2026-10-06

> AI generated.

This release changes only the README. Nothing changes in the skills,
and you do not have to do anything.

### Changes

- The Contributing section of the README describes how a release is
  made now.

## 1.4.0 – 2026-10-06

> AI generated. Reviewed by Johnny.

Version 4.0 of the JD CLI no longer keeps its files in `~/.jd`. With
this release, the `jdex` skill finds the configuration file and the
CLI at their new paths. Update the skills before you move your
configuration file. The preferred way to install the skills is
`npx skills add johnnydecimal/skills`. If you installed the skills
that way, run `npx skills update` to get this release. Refer to the
[README](https://github.com/johnnydecimal/skills#install) for the
instructions.

### Changes

- `jdex` looks for the configuration file at
  `~/.config/johnnydecimal/config.json`. If you have the JD CLI,
  `jdex` gets the path from `jd paths config`.
- `jdex` looks for the JD CLI at
  `~/.local/share/johnnydecimal/cli/bin/jd`.
- If your configuration file or your JD CLI is still in `~/.jd`,
  `jdex` continues to use it. `jdex` tells you one time that you can
  move it, and asks before it does anything.
- The README gives the new path of the configuration file. It also
  says that `npx skills add johnnydecimal/skills` is the preferred
  way to install, and that `npx skills update` updates the skills.

## 1.3.0 – 2026-09-15

> AI generated. Reviewed by Johnny.

This release gives the configuration file one home, the JD CLI, and
makes the `jdex` skill load for a move in.

### Changes

- `jdex` no longer finds the user's systems or writes
  `~/.jd/config.json` itself. When the config is missing, it runs
  `jd agent-setup`, the CLI's own prompt, and follows it. If the CLI
  is not installed, it calls `install_cli` on the server first. The
  search steps and the JSON example are gone from the skill.
- The skill loads when the user asks to move in to their system or to
  put their existing files into it, so the Moving in section is in
  context before `move_in` is called.
- `jd move` is named next to `jd new` as a beta feature the user
  turns on.
- The README says the CLI writes the config when you skip it.

## 1.2.0 – 2026-09-15

> AI generated. Reviewed by Johnny.

This release adds a Filing section to the `jdex` skill. Filing puts a
file into an ID, under a name that sorts.

### Features

- `jdex` has a Filing section. It holds the agent-side rules: the
  proposed name, the subfolder decision, the note line, and a folder
  that moves whole. The published rules for names and subfolders come
  from the server, with `get_documentation` for `naming-files` and
  `subfolder-patterns`.
- The move is one `jd move` call. It renames the file and makes the
  subfolder as it goes. The agent reads `jd move --help` for the
  syntax, so the skill carries no copy of it.
- The skill loads when the user asks to file, name, or rename a file.
- Moving in points at Filing for names and subfolders.

### Changes

- The README says the skill proposes a name for each file, and a
  subfolder when a batch has a group.
- The prerequisites line says the JD CLI moves files under Moving in
  and Filing. Before, it said the agent moves no file outside Moving in.

## 1.1.0 – 2026-09-13

> AI generated. Reviewed by Johnny.

This release adds a Moving in section to the `jdex` skill. Moving in puts
your existing files into the system you have installed.

### Features

- `jdex` has a Moving in section. The server's `move_in` tool holds the
  process. The skill holds the local half: the JD CLI moves each file
  with `jd move`, the run's state lives in the `00.05` note, and the
  answer to the contents question is recorded once.
- The prerequisites line now says the skill moves no files itself, and
  points to Moving in for the CLI.

### Changes

- The README says what Moving in does, and that the JD CLI is also
  needed to move files.

## 1.0.0 – 2026-09-12

- First versioned release.
- Add `LICENSE`. The skills are MIT.
- Add the Claude Code plugin manifest, so `claude plugins install` works as well as `npx skills add`.
- Add `agents/openai.yaml` to each skill, so Codex shows a display name and a short description.
- Add `license` and `compatibility` to the skill frontmatter.
