# Contributing Guidelines

👍🎉 First off, thanks for taking the time to contribute! 🎉👍

Here you will find guidelines for contributing to [TRaSH Guides](https://trash-guides.info/). These are mostly guidelines, not rules. Use your best judgment and feel free to propose changes to this document in a pull request.

## Guidelines

- Ensure you're editing the latest version.
- If you suggest changes, ensure they don't cause any issues, inconsistencies or breakages elsewhere in the guides.
- After the modifications, verify that you do not receive any [markdownlint](https://github.com/markdownlint/markdownlint/blob/master/docs/RULES.md) errors.
- If the `metadata.json` and `metadata.schema.json` require changes, announce it first in the Discord `#development` channel and ping `voidpointer` and `nitsua` to prevent disruption to third-party apps :bangbang:

## Index

- [Branch naming](#branch-naming)
- [Pull Request naming](#pull-request-naming)
    - [Types](#types)
    - [Guide categories](#guide-categories)
- [Radarr/Sonarr Custom Format (JSON](#radarrsonarr-custom-format-json)
    - [Release Group Reclassifications, Removals, or Additions](#release-group-reclassifications-removals-or-additions)
    - [General Guidelines](#general-guidelines)
    - [JSON File Naming](#file-naming)
    - [Hashcode](#hashcode)
    - [Regex Test Cases](#regex-test-cases)
    - [Scoring](#scoring)
- [YAML file naming](#yaml-file-naming)
- [Quality Profiles and 3rd party sync apps](#quality-profiles-and-3rd-party-sync-apps)
    - [quality-profiles](#quality-profiles)
    - [cf-groups](#cf-groups)
        - [Group Specific settings](#group-specific-settings)
        - [Group Custom Format specific settings](#group-custom-format-specific-settings)
    - [quality-profile-groups](#quality-profile-groups)
    - [conflicts](#conflicts)
- [Quality-profile guide autopopulation](#quality-profile-guide-autopopulation)
    - [Authoring contract](#authoring-contract)
    - [Per-profile overrides](#per-profile-overrides)
    - [Adding a new cf-group](#adding-a-new-cf-group)
    - ["Pick a profile" decision flowcharts](#pick-a-profile-decision-flowcharts)
- [Recommendations](#recommendations)
    - [Preview Docs Locally](#preview-docs-locally)
    - [Preview after Pull Request](#preview-after-pull-request)

## Branch naming

> [!IMPORTANT]
> We're trying to be as consistent as possible because of the automation of the changelog.

- **feat/xxx** Commits that adds a new feature
- **fix/xxx** Commits that fixes a bug/issue
- **style/xxx** Commits that do not affect the meaning (white-space, formatting, missing semi-colons, grammar, etc.)
- **chore/xxx** Miscellaneous commits (administrative, cleanup, backend, etc.)

> [!note]
> Where `xxx` can stand for the main [Guide Categories](#guide-categories) in the guide.

_Examples:_

- `feat/Starr-ELEANOR-to-Scene-CF`
- `feat/radarr-CiNEPHiLES-to-Remux-Tier-02`
- `style/radarr minor-grammar corrections`
- `fix/starr-dv-hdr10-cf-should-match-dv-hdr10+`

## Pull Request naming

> [!IMPORTANT]
> Because the changelog is created automatically, we want to make the PR name as clear and consistent as possible.

The PR naming consists of 3 parts.

part1(part2): part3 => type(guide category): short detailed descriptions

### Types

[Source](https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13#types)

- **feat(xxx):** Commits that adds a new feature
- **fix(xxx):** Commits that fixes a bug/issue
- **style(xxx):** Commits that do not affect the meaning (white-space, formatting, missing semi-colons, grammar, etc)
- **chore(xxx):** Miscellaneous commits (administrative, cleanup, backend, etc)

> [!note]
> Where `xxx` can stand for the main [Guide Categories](#guide-categories) in the guide.

### Guide categories

The following Guide categories can be used for the PR name.

```yml
- type(radarr): #Radarr related
- type(radarr-german): #Radarr related but for the German guides
- type(radarr-french): #Radarr related but for the French guides
- type(radarr-anime): #Radarr related but for the Anime guides
- type(sonarr): #Sonarr related
- type(sonarr-german): #Sonarr related but for the German guides
- type(sonarr-french): #Sonarr related but for the French guides
- type(sonarr-anime): #Sonarr related but for the Anime guides
- type(starr): #Sonarr and Radarr related
- type(starr-german): #Sonarr and Radarr related but for the German guides
- type(starr-french): #Sonarr and Radarr related but for the French guides
- type(starr-anime): #Sonarr and Radarr related but for the Anime guides
- type(prowlarr): #Prowlarr related
- type(lidarr): #Lidarr related
- type(bazarr): #Bazarr related
- type(hardlinks): #Hardlinks/File and Folder Structure related
- type(downloaders): #Downloaders related
- type(plex): #Plex related
- type(guide-sync): # Officially supported third-party party Guide Sync Tools related
- type(misc): #Miscellaneous guides that do not fit in any other categories but are still related to Radarr/Sonarr, etc
- type(glossary): #Any additions/changes to the glossary page
```

_Examples:_

- feat(guide-sync): Add more groups to give the user more personal options
- feat(guide-sync): Add new Quality Profiles for Radarr/Sonarr
- feat(starr): [NEW Guide] How does the current rank logic work
- feat(downloaders): [NZBGet] Updated the guide to reflect the recent changes with v24.5

## When doing a PR that is WIP

> [!TIP]
> When doing a PR that is in progress and not yet complete/ready for review or not yet done fully, please ensure it is a **DRAFT Pull Request**

## Radarr/Sonarr Custom Format (JSON)

### Release Group Reclassifications, Removals, or Additions

> [!WARNING]
> **When adding a release group to a Custom Format, please explain why it's added/removed/moved in the PR.**

You can add a single group by hand (see below) or use the automation:

> [!TIP]
> **Adding a single group is easiest via the [Add Release Group workflow](https://github.com/TRaSH-Guides/Guides/actions/workflows/add-release-group.yml).** From the Actions tab choose **Run workflow**, pick the group-list Custom Format, enter the group/title name and a reason, and it opens the PR for you (across Radarr and Sonarr automatically, with the correct `ReleaseGroupSpecification` / `ReleaseTitleSpecification` and regex). Hand-editing the JSON is still fine — see below.

### General Guidelines

> [!CAUTION]
>
> - The names of the Custom Format and the JSON must be identical. :bangbang:
> - No hashcode can exist multiple times :bangbang:
>
- Tiers only hold release groups that have at least done several dozen objectively high-quality releases or are added for a specific reason. (If they do mainly niche stuff and/or foreign stuff, they won't be added)
- All Tier Groups must use retail sources. Fanres and upscaled groups are forbidden. This is due to the high effort required and the near impossibility of systematically guaranteeing quality without manually checking every single movie.
- JSON file format shall consist of the following TRaSH-specific data appended to the JSON exported from Starr

```json
{
    "trash_id": "HASHCODE",
    "trash_scores": {
        "default": 50,
        "some_other_profile": 100
    },
    "trash_regex": "https://regex101.com/r/pADWJD/5",
STARRJSONEXPORT
}
```

General Structure

- JSON file name - the name of the [json file](#file-naming)
- `trash_id` - Generated [HashCode](#hashcode) for the Custom Format
- `trash_scores` - JSON object of [score(s) for the Custom Format](#scoring). Note that Custom Formats with Default Scores of 0 should NOT have a `trash_scores.default`
- `trash_regex` - Link to [regex test cases](#regex-test-cases) for regex
- STARRJSONEXPORT - The exported custom format created within Starr. Note that this will have a leading `{` that will need to have the trash-specific regex added after it.

### File Naming

> [!CAUTION]
> JSON file names are always written in lowercase. Spaces must be replaced by dashes, `plus` should be used instead of the `+` symbol, and no spaces or special characters should be used except for dashes. :bangbang:

### Hashcode

- When adding the hashcode for **Radarr**, use the following naming convention: `CF_name` e.g., the Custom Format `BR-DISK` would be the hash of [`BR-DISK`](https://md5.gromweb.com/?string=BR-DISK)
When adding the hashcode for **Radarr Anime**, use the following naming convention: `Radarr Anime CF_name`. For example, the Custom Format `BR-DISK` would be the hash of [`Radarr Anime BR-DISK`](https://md5.gromweb.com/?string=Radarr+Anime+BR-DISK).
- When adding the hashcode for **Sonarr**, use the following naming convention: `Sonarr CF_name` e.g. the Custom Format `BR-DISK` would be the hash of [`Sonarr BR-DISK`](https://md5.gromweb.com/?string=Sonarr+BR-DISK).
- When adding the hashcode for **Sonarr Anime**, use the following naming convention: `Sonarr Anime CF_name` e.g. the Custom Format `BR-DISK` would be the hash of [`Sonarr Anime BR-DISK`](https://md5.gromweb.com/?string=Sonarr+Anime+BR-DISK).

### Regex Test Cases

- Provide a link to your regex example of your Custom Format using the following [Template](https://regex101.com/r/4DypIW/1).

When adding a regex test case:

- Replace the actual movie name with `Movie`.
- Replace the actual Series name/title with `Series`.
- Replace the actual group name with `RlsGrp`

When updating or adding a new CF, the test case URL (`trash_regex`) needs to be prepended to the exported from Starr JSON.

```json
{
    "trash_regex": "https://regex101.com/r/pADWJD/5"
}
```

### Scoring

- Scores must be added as JSON objects under `trash_scores`, for example:

```json
{
    "trash_scores": {
        "default": 50,
        "some_other_profile": 100
    }
}
```

- This allows for Custom Formats to be assigned different scores for different profiles
- Default Scores of 0 (e.g., as in `trash_scores.default`) are FORBIDDEN

## YAML file naming

- YAML file names are always written in lowercase. Spaces must be replaced by dashes, `plus` should be used instead of the `+` symbol, and no spaces or special characters should be used except for dashes. :bangbang:

> [!CAUTION]
>
> - If a hashcode is needed **No** hashcode can exist multiple times :bangbang:
>
- Use [this website](https://md5.gromweb.com) to generate an md5 hash

## Quality Profiles and 3rd party sync apps

> [!IMPORTANT]
> When creating a new quality profile or editing an existing one, it's mandatory to ensure that these settings are updated/added to the following locations for the third-party sync apps.

- Radarr: `docs/json/radarr/quality-profiles`
    - `docs/json/radarr/cf-groups`
    - `docs/json/radarr/quality-profile-groups/groups.json`
    - `docs/json/radarr/conflicts.json`
- Sonarr: `docs/json/sonarr/quality-profiles`
    - `docs/json/sonarr/cf-groups`
    - `docs/json/sonarr/quality-profile-groups/groups.json`
    - `docs/json/sonarr/conflicts.json`

- `docs/json/xxxarr/quality-profiles` = The base quality profile with all the mandatory Custom Formats.
- `docs/json/xxxarr/cf-groups` = The optional/User choices that wouldn't break the Quality Profile.
- `docs/json/xxxarr/quality-profile-groups` = The `groups.json` file contains an array of groups. The order of groups determines display order, and profiles within each group are sorted alphabetically by their name.
- `docs/json/xxxarr/conflicts.json` = Declares mutually exclusive Custom Formats so sync tools can warn users about conflicting selections.

### quality-profiles

The quality-profiles hold the basic quality profile settings that you also see in the Radarr/Sonarr GUI.

![image](https://github.com/user-attachments/assets/b2d743d8-0f1e-41bd-baa1-7ceaf52c43cc)

> [!TIP]
> Use one of the existing quality-profiles.json files as your base.

- JSON file name - use the name of the quality profile that you used in the `"name":' in the JSON

> [!CAUTION]
> JSON file names are always written in lowercase, spaces are replaced by a dash, and no spaces or special characters except a dash :bangbang:

- `trash_id` - Generated [HashCode](#hashcode) for the profile name you used for the `"name":' in the JSON
- `name` - Quality Profile name.
    - If the profile is for a foreign language, start with `[Language]` => example: `[German] HD Bluray + WEB`.
    - If the profile is for anime, start with `[Anime]` => example: `[Anime] Something`.
- `trash_description` - Description of what the quality profile covers => example: `Quality Profile that covers:<br>- WEBDL: 1080p<br>- Bluray: 720p, 1080p`
    - The following HTML code is allowed in the description: `<b>`, `</b>`, `<br>` and `<a href="link-here" target="_blank">text-here</a>`.
- `trash_quality_definition` - Suggested Quality Size. **(Optional, used by Sonarr v5 and newer)** => One entry that maps a readable label to the `trash_id` of a file in `docs/json/sonarr/quality-size`. Sync apps match only the `trash_id`, so the label is for readability.
    - series: { "series": "bef99584217af744e404ed44a33af589" }
    - anime: { "anime": "387e6278d8e06083d813358762e0ac63" }

    Example:

    ```json
    {
    ...
    "trash_quality_definition": { "series": "bef99584217af744e404ed44a33af589" },
    ...
    }
    ```

- `group` — Sort order to ensure the quality profiles stay together. The default public guide will always be the first.
    - [1-9] English/International Public Guides (None Anime).
    - [11-19] German Guides (Incl. Anime).
    - [21-29] French Guides (Incl. Anime).
    - [81-89] English/International Public Guides (Anime).
    - [91-99] Restricted Use.
- `upgradeAllowed` - Upgrades Allowed.
- `cutoff` - Upgrade Until.
- `minFormatScore` - Minimum Custom Format Score.
- `cutoffFormatScore` - Upgrade Until Custom Format Score.
- `minUpgradeFormatScore` - Minimum Custom Format Score Increment.
- `language` - Language. **(This is only for Radarr)**
- `items` - Qualities. => The allowed quality sources are in reverse order, meaning that the highest quality allowed in your profile is at the bottom of the list.
- `formatItems` - Custom Formats. => The mandatory Custom Formats that are needed for this quality profiles, excluding the ones that are added with the [cf-groups](cf-groups)

### cf-groups

The cf-groups can hold several Custom Formats.
Depending on the chosen profile, the end user gets a selection of groups where certain groups are enabled by default with certain Custom Formats or some groups holding Custom Formats that the end user can choose if they want to have it enabled or disabled.

The cf-group.json exists of two properties.

- Green is the group properties.
- Blue is the Custom Format properties.

![image](https://github.com/user-attachments/assets/0776b71e-ff55-4d36-aea2-fb7034e64477)

> [!TIP]
> Use one of the existing cf-groups.json files as an example.

#### Group Specific settings

> [!note]
>
> - All Groups are optional and by default disabled. The user can enable or disable the group (If the CF should always be enabled, put it in the [quality profile](#quality-profiles-explanation))
> - If you want the group to be enabled by default, add `"default": "true",` above `"custom_formats": [`. (If the group does not have to be enabled by default, there is no need to add `"default": "false",`)

- JSON file name - use the name of the quality profile that you used in the `"name":' in the JSON

> [!CAUTION]
> JSON file names are always written in lowercase, spaces are replaced by a dash, and no spaces or special characters except a dash :bangbang:

- `trash_id` - Generated [HashCode](#hashcode) for the group name you used for the `"name":' in the JSON
- `name` - Group name.
    - If the group is for a foreign language, start with `[Language]` => example: `[German] HD Bluray + WEB`.
    - If the group is for anime, start with `[Anime]` => example: `[Anime] Something`.
- `trash_description` - Description of what the group covers => example: `Collection of UK Streaming Services for Radarr`
    - The following HTML code is allowed in the description: `<b>`, `</b>`, `<br>` and `<a href="link-here" target="_blank">text-here</a>`.
- `default": "true"` - [**OPTIONAL**] If you want the group to be enabled by default.

#### Group Custom Format specific settings

> [!note]
>
> - `required: true` => If the group is enabled, all the CF in that group are enabled, but the end user can still disable the full group (no individual choosing possible).
> - `required: false` => If the group is enabled, the end user can choose which CF he wants to be added individually, and they are not checked by default.
> - `default: true`/`required: false` => If the group is enabled, the end user can choose which CF he wants to be added individually, and they are checked by default.

- `custom_formats` -
    - `name` - CF name found in the JSON.
    - `trash_id` - CF trash_id found in the JSON.
    - `required` - [true|false] See the above note for a description
    - `default": "true"` - [**OPTIONAL**] If you want the CF to be enabled by default.
- `quality_profiles`
    - `include` - Quality profiles that receive this CF group, using the profile `name` and `trash_id`.

### quality-profile-groups

Quality profile groups organize quality profiles into logical categories for easier discovery and selection.

- Radarr: `docs/json/radarr/quality-profile-groups/groups.json`
- Sonarr: `docs/json/sonarr/quality-profile-groups/groups.json`

The `groups.json` file contains an array of groups. The order of groups determines display order, and profiles within each group are sorted alphabetically by their name.

```json
[
    {
        "name": "Standard",
        "profiles": ["trash_id_1", "trash_id_2"]
    },
    {
        "name": "Anime",
        "profiles": ["trash_id_3"]
    }
]
```

- `name` - Display name for the profile group
- `profiles` - Array of quality profile `trash_id` values belonging to this group

> [!IMPORTANT]
> All `trash_id` values in the `profiles` array must correspond to existing quality profiles in the `quality-profiles` directory. Each quality profile should belong to exactly one group.

### conflicts

The conflicts file declares Custom Formats that are mutually exclusive. Sync tools read this to warn users when they pick CFs that don't make sense together (for example, two SDR variants in the same profile).

- Radarr: `docs/json/radarr/conflicts.json`
- Sonarr: `docs/json/sonarr/conflicts.json`

Each file has a `custom_formats` array, and each entry in that array is one conflict group. Inside a group, the `trash_id` is the object key and the value holds `name` and `desc`:

```json
{
    "custom_formats": [
        {
            "9c38ebb7384dada637be8899efa68e6f": {
                "name": "SDR",
                "desc": ""
            },
            "25c12f78430a3a23413652cbd1d48d77": {
                "name": "SDR (no WEBDL)",
                "desc": ""
            }
        }
    ]
}
```

- All CFs within a group are mutually exclusive with each other. A group must have at least 2 entries.
- `name` is a human-readable comment. It has no functional effect; keep it in sync with the real CF name so you can tell at a glance which `trash_id` is which.
- `desc` is an optional free-text field for longer maintainer notes. No formatting rules.
- The schema (`schemas/conflicts.schema.json`) validates that keys are 32-character hex strings.
- When you add a new CF that conflicts with an existing one, add or update the conflict group in the relevant `conflicts.json` file.

---

## Quality-profile guide autopopulation

The per-profile required/optional CF tables shown on every `radarr-setup-quality-profiles*.md` (and Sonarr equivalent) are **generated at build time by a Jinja macro** that reads the cf-groups JSON data directly. This means a new cf-group added under `docs/json/{app}/cf-groups/` automatically surfaces on every quality-profile guide page whose profile name appears in that cf-group's `quality_profiles.include` map — no markdown edit needed.

### Authoring contract

The macro is `render_profile_cfs(app, profile_name, ...)`, defined in `main.py` at the repo root and exposed by the [`mkdocs-macros-plugin`](https://mkdocs-macros-plugin.readthedocs.io/). Call sites look like:

```jinja
[[ render_profile_cfs('radarr', 'Remux + WEB 2160p') ]]
```

`profile_name` must match the exact `name` field of the target `docs/json/{app}/quality-profiles/<slug>.json` file. Typos are caught by `scripts/validate-quality-profiles.py` at pre-commit time; an unknown `app` or a `profile_name` with no custom formats also raises a build error at `mkdocs build` time (the macros plugin's `on_error_fail` is enabled), so a typo can't silently drop a profile's tables.

When one guide section covers several profiles (the French VOSTFR, MULTi.VF, and MULTi.VO variants), pass a list of profile names. A table whose scores differ between the profiles gets one score column per profile, labelled from the bracketed part of the name; any other table keeps the single `Score` column:

```jinja
[[ render_profile_cfs('radarr', ['[French VOSTFR] HD Bluray + WEB', '[French MULTi.VF] HD Bluray + WEB', '[French MULTi.VO] HD Bluray + WEB']) ]]
```

The macro selects Custom Formats the same way sync tools do:

- **Required** = the profile's `formatItems` (one `[Required] Profile Custom Formats` table), plus the `required: true` and `default: true` CFs of every cf-group whose `quality_profiles.include` contains `profile_name` and that has `"default": "true"`.
- **Optional** = every other CF of those groups, and all CFs of the attached groups that are not default.

For each such cf-group the macro emits:

```markdown
??? abstract "<group.name> - [Click to show/hide]"

    <optional info block, if set>

    | Custom Format | Score | Trash ID |
    | --- | :---: | --- |
    | [<cf.name>](/<App>/<App>-collection-of-custom-formats/#<cf-slug>) | <score> | <trash_id> |
    ...
```

A cf-group may set an optional top-level `info` field: a markdown string rendered above the table, inside the same collapsible admonition. Use it for narrative guidance the table itself can't convey, e.g. `docs/json/{radarr,sonarr}/cf-groups/audio-formats.json` and `hdr-formats-hdr.json` carry a "why should I choose this" block. It's the only supported way to add custom guide content above a generated group table; the field is documented in `schemas/cf-groups.schema.json`.

Each CF row's `<score>` comes from `cf.trash_scores[<profile's trash_score_set>]`, falling back to `cf.trash_scores.default`, and finally `0` for informational CFs with no `trash_scores`. A CF that appears in more than one table is only listed in the first one. Bucketing follows the data (see above) unless an override changes it (see below).

### Per-profile overrides

The data layer (`cf-groups/*.json`, `cf/*.json`) is the canonical source of truth for **sync-tool consumers** (Recyclarr, Notifiarr, Trash-Sync). Guide-rendering tweaks that should NOT change the data layer live in `docs/json/{app}/quality-profile-groups/groups.json` under an optional `profile_overrides` block, keyed by the profile slug:

```json
{
    "name": "Standard",
    "profiles": {
        "remux-web-2160p": "fd161a61e3ab826d3a22d53f935696dd"
    },
    "profile_overrides": {
        "remux-web-2160p": {
            "profile_name": "Remux + WEB 2160p",
            "force_optional": ["audio-formats", "optional-golden-rule-uhd"]
        }
    }
}
```

| Field | Purpose |
| --- | --- |
| `profile_name` | The profile's `name` field, repeated here so the override is self-documenting. The validator enforces it matches the actual profile. |
| `add_groups[]` | Force-attach a cf-group to this profile even when its own `quality_profiles.include` map doesn't list the profile. Useful for cf-groups currently mapped only to `Base Profile`. |
| `exclude_groups[]` | Drop a cf-group on this profile even if its `include` map lists it. |
| `force_required[]` / `force_optional[]` | Override the cf-group's top-level `default` flag for guide rendering only. The data-layer flag is untouched, so sync-tool behavior is unchanged. |
| `include_cfs{<group>: [...]}` | Per-cf-group CF whitelist. Renders only the listed CFs from that group on this profile. |
| `exclude_cfs{<group>: [...]}` | Per-cf-group CF blacklist; inverse of `include_cfs`. |
| `documented_elsewhere[]` | CF filename slugs that a hand-written include in the same guide section already documents (with its own notes). The macro omits them from every generated table for this profile so a CF is never listed twice. Remove a slug when you delete the include that documents it. |

**Reverting a per-profile decision** is a one-line edit: delete the override field, and the macro falls back to whatever the data layer says. No data edits, no behavioural change for sync tools.

### Adding a new cf-group

1. Drop `docs/json/{app}/cf-groups/<group-slug>.json` with the schema documented in [cf-groups](#cf-groups).
2. List every quality-profile name the group should appear on in `quality_profiles.include`. This is the macro's primary filter.
3. Set the top-level `default` to `"true"` if the group should be on by default for sync tools. Only its `required: true` and `default: true` CFs then render under **Required**; omit the field for an opt-in group, which renders entirely under **Optional**.
4. Run `pre-commit run -a`. The validators ensure every referenced CF and profile name resolves.
5. Build the site (`mkdocs build --strict`) — the group will surface on every guide page whose profile name you listed.

If the rendered placement is wrong for one specific profile, fix the data (the profile's `formatItems`, or the cf-group's `default`/`required` flags) so guide and sync tools agree. Use a `force_required` / `force_optional` entry in `groups.json` `profile_overrides` only for a guide-only exception.

### "Pick a profile" decision flowcharts

The per-app decision charts (`includes/starr/_pick-a-profile-chart-{radarr,sonarr}*.md`) are hand-maintained mermaid `flowchart TD` diagrams, one per audience scope:

- `_pick-a-profile-chart-radarr.md` / `_pick-a-profile-chart-sonarr.md` — Standard + SQP only; foreign-language guides are referenced via dashed pointer nodes.
- `_pick-a-profile-chart-radarr-german.md` / `_pick-a-profile-chart-sonarr-german.md` — German profiles only.
- `_pick-a-profile-chart-radarr-french.md` / `_pick-a-profile-chart-sonarr-french.md` — French profiles only.

Each chart has a wrapper include (`how-to-pick-a-profile-flowchart-*.md`) that adds an "Open this flowchart in a full-size view" button to the guide page. The chart itself renders only on the standalone `docs/{Radarr,Sonarr}/pick-a-profile-flowchart*.md` pages, at full viewport width.

When you add or rename a quality profile, also update the matching chart so every leaf node remains a real profile.

Material's Mermaid theme overrides `classDef` text colors, so wrap each decision and leaf label in an inline `<span style='color:...'>` (dark text on decision nodes, white on leaf nodes) to keep contrast in both light and dark mode. Avoid `font-weight:bold` in `classDef`: the label is measured before the style applies and the bold text overflows its box.

---

## Recommendations

### Pre-commit (autofix)

This repo uses [pre-commit](https://pre-commit.com/) to automatically fix common issues (markdown formatting, table alignment, YAML lint, etc.) before you commit.

```bash
pip install pre-commit
pre-commit install
```

Once installed, pre-commit runs automatically on `git commit` and will auto-fix what it can. If files are modified by the hooks, simply `git add` the changes and commit again.

### VS Code

Use [VSCode](https://code.visualstudio.com/) for editing. VS Code should recommend extensions to you
based on the `.vscode/extensions.json` file, you should install all of them.

## Preview Docs Locally

### Prerequisites

These prerequisites are taken from the [mkdocs installation instructions][mkdocinstall].

- Install a recent version of [Python 3](https://www.python.org/).
- `pip` is also required, but it should come with Python. Run `pip --version` to check if it's available and working. See the [installation instructions](https://pip.pypa.io/en/stable/installation/).

[mkdocinstall]: https://www.mkdocs.org/user-guide/installation/

Alternatively, you can check out the Docker container and instructions maintained by [zakkarry](https://github.com/zakkarry) specifically for developing the guides [here](https://gist.github.com/zakkarry/1305f713539c9fee22bdeeddcff3a263). The documentation in the README explains the installation process.

### Mkdocs Installation

First, install mkdocs:

```bash
pip install mkdocs
```

Then, you can install dependent modules using the command below. This command should be run in the repository's root directory (i.e., where the `requirements.txt` file is). If the `pip` command does
If it doesn't work, please check the mkdocs installation page linked in the Prerequisite section above.

```bash
pip install -r docs/requirements.txt
```

Once everything is installed, run the command below to start a local dev server to preview your
changes to mkdocs:

```bash
mkdocs serve
```

### Preview after Pull Request

After the Pull Request is pushed to GitHub and clears all checks, you can now get a Branch Preview URL.
