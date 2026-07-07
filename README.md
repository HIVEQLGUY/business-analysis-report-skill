# Business Analysis Report Skill

This repository contains only the `business-analysis-report` Codex Skill and its optional Codex plugin wrapper.

## What It Does

`business-analysis-report` turns vague business topics into executable, evidence-aware business analysis reports. It helps an agent clarify analysis goals, build reference baselines, identify anomalies and opportunities, validate hypotheses, derive actions, track effects, and record data gaps.

## Repository Layout

- `business-analysis-report/`: the standalone Codex Skill.
- `plugins/business-analysis-report/`: Codex plugin wrapper for showing the Skill in plugin options.
- `.agents/plugins/marketplace.json`: marketplace entry for the plugin wrapper.

## Install As A Skill

Ask Codex to install the Skill from this GitHub path:

```text
Install the skill from https://github.com/HIVEQLGUY/business-analysis-report-skill/tree/main/business-analysis-report
```

Or use the installer script:

```bash
python scripts/install-skill-from-github.py --url https://github.com/HIVEQLGUY/business-analysis-report-skill/tree/main/business-analysis-report
```

Restart Codex after installation.

## Use As A Plugin

Clone this repository, then add or open the marketplace at:

```text
.agents/plugins/marketplace.json
```

The plugin source points to:

```text
./plugins/business-analysis-report
```

## Skill Name

Use it in Codex as:

```text
$business-analysis-report
```
