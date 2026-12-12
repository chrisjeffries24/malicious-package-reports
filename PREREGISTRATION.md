# Pre-registration: who finds malicious packages, and are they ever found twice?

Written on 12 December 2026, after the repository had been cloned and the number of report files per ecosystem had been counted, and after one record (a crates.io package) had been opened to see the field names. Nothing else had been read or counted. The ecosystem shares in Q1 are therefore not a prediction.

## The question

The OpenSSF Malicious Packages repository collects reports of malicious packages in public package registries, in the OSV format, from several automated and human sources. Which ecosystems do the reports concern, when do they arrive, which sources supply them, and how often is the same package reported by more than one source?

## What is read

- One snapshot: a shallow clone (depth 1) of `github.com/ossf/malicious-packages`, taken on 12 December 2026. The commit is recorded in the output. Apache-2.0 licence, stated in the repository.
- Every file under `osv/malicious/<ecosystem>/<package>/MAL-*.json`. Files are read straight from git, never from a checked-out folder, because some package names contain characters Windows cannot store in a file name.
- Fields used: the ecosystem and package from the path, `published`, `affected[].versions`, `credits[].name`, `database_specific["malicious-packages-origins"][].source`. The free-text `details` is not parsed.
- Nothing is downloaded, installed or run from any package. No package name is published.

## Measures, fixed in advance

- **Q1.** Reports per ecosystem, and each ecosystem's share. Descriptive only: report counts say how much has been reported, not how much exists, and registries differ greatly in size and in how much they are scanned.
- **Q2.** Reports per publication month, and concentration: the share of all reports published on the busiest day, on the five busiest days, and on the busiest 1% of days that have at least one report. **H1:** the busiest 1% of days hold more than one third of all reports.
- **Q3.** Sources: the share of reports that list each `source`. A report listing several sources counts once for each. **H2:** one source supplies more than half of all reports.
- **Q4.** Corroboration: the share of reports that list two or more distinct sources. **H3:** fewer than 10% do.
- **Q5.** Versions: the share of reports that name exactly one version, two or more versions, or none. **H4:** more than half name exactly one version.
- **Q6.** Packages: distinct packages against report files, and how many packages have more than one report.
- **Q7.** Credits: how many distinct finder names appear in `credits`, and the share of reports with at least one credited finder. Finder names are counted, never published, because some may be individual people. Only the source identifiers from Q3, which name tools and datasets, are published.

## Publication rule

Totals and source identifiers only. No package name, no finder name, no link to any individual report. Hypotheses are reported as met or not met, with the number, whichever way they fall.

## Limits we state now

- A report is a claim that a package was malicious. The repository does not say whether the registry removed it, or when.
- `published` is when the report was added to this repository, not when the package was uploaded or found.
- One snapshot. Reports are added and amended every day.
- One person ran this. No one has reviewed it.

## Amendments, written after the first totals were seen

The first run showed that three days held more than half of all reports, so these checks were added. None of them was pre-registered, and they are reported as exploratory.

- **Undated reports.** 182 reports carry no `published` date. They are left out of the month and day figures, and counted on their own. The first run wrongly treated them as one day; this was fixed before anything was reported.
- **Busiest days in detail.** For the five busiest days, the number of reports by source.
- **Version ranges.** H4 failed because most reports list no explicit version, so we also count how many carry version ranges instead.
- **The `tea.xyz` wording.** We read the `details` text of a few reports from the busiest days and saw they all describe one named campaign. We then counted every report whose `details` contains the text `tea.xyz`, and recomputed the ecosystem shares and the corroboration share without them. This is a text match, so it can miss or catch reports wrongly.
- **Finder names.** We show a name only where one name is credited on at least 100 reports, and hide any name that belongs to an individual person (`--hide`). The pre-registration said source identifiers name tools and datasets; one of them is a person's handle, which is hidden for the same reason.
- **No source listed.** 40,220 reports list no source in `database_specific`. We counted how many of these credit a finder by name.
