# Example Transcender

An agent skill that treats every example as a floor to exceed, not a model to reproduce. It reorganizes the work so that the example has less influence on the result.

## How it works

1. Generate an independent solution space before reading the example closely.
2. Abstract the example into intent and structure, dropping its wording and entities.
3. Collect at least five alternative approaches.
4. Exceed the example along eight explicit axes.
5. Audit the result for surface, structural and framing mimicry before delivery.

## Installation

Clone this repository and enter its directory.

```sh
git clone https://github.com/massimobanfi79-tech/example-transcender.git
cd example-transcender
```

Set `PROJECT` to the path of your existing project, then choose one installation command.

### Codex

```sh
mkdir -p "$PROJECT/.agents/skills"
cp -R skills/example-transcender "$PROJECT/.agents/skills/"
```

### Claude Code

```sh
mkdir -p "$PROJECT/.claude/skills"
cp -R skills/example-transcender "$PROJECT/.claude/skills/"
```

For claude.ai, upload `example-transcender.skill` as a custom skill.

Start a new session and give an example, such as “Here's a report I like, do the same for my project.”

## Contents

- `skills/example-transcender/SKILL.md` contains the main instructions.
- `skills/example-transcender/references/` contains the anti-anchoring protocol, the multi-angle collection method, the transcendence grids and the anti-mimicry audit.
- `example-transcender.skill` is the packaged version of the same files.

## Evidence

The design draws on published work on anchoring and copy bias in language models (arXiv 2412.06593, 2410.01288, 2411.12591, 2310.17877 and ScienceDirect S2214635024000868). These studies did not test this skill, and several of its thresholds are design choices rather than measured values.

## Reuse

This repository is public. No reuse license is declared. Contact the rights holder for permission to redistribute or integrate the material into another project.
