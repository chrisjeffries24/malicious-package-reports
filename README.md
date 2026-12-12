# malicious-package-reports

Counts from the OpenSSF Malicious Packages repository: which ecosystems the reports concern, when they arrive, which feeds supply them and how often two feeds agree. Case file 0520 by Blackhat & Co.: https://blackhatandco.com/case-malicious-packages.html

`scripts/malreports.py` reads every report straight from git (so it also works on Windows, where some package names cannot be written as file names) and writes totals only. It never installs, downloads or runs any package, and it writes no package name.

    git clone --depth 1 https://github.com/ossf/malicious-packages.git repo
    python scripts/malreports.py repo --json summary.json

Python 3.9+, standard library only, git on the PATH. A full run takes under a minute.

- `PREREGISTRATION.md` the questions and the four hypotheses, written after the file counts per ecosystem were seen and before anything else was counted, with the amendments added afterwards and labelled as such
- `data/summary.json` the totals for the snapshot (commit `9901c65`, 11 December 2026)
- `data/README.txt` notes on the snapshot and its limits

The reports belong to the OpenSSF Malicious Packages project (Apache-2.0). This repository holds our counts, not their reports. MIT licence for our code.
