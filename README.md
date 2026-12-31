[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/TheBenMeadows/brouwer-cwc-mirror/badge)](https://scorecard.dev/viewer/?uri=github.com/TheBenMeadows/brouwer-cwc-mirror)

# brouwer-cwc-mirror

This repository is an unmodified copy of the table of constant-weight codes at https://aeb.win.tue.nl/codes/Andw.html, maintained by A. E. Brouwer, and of the code files that the page links to under https://aeb.win.tue.nl/codes/cwc/.

The codes are the work of the contributors named in his table. This mirror exists so that tools without access to that site can read them.

## Files

- `Andw.html`: the table page as served.
- `cwc/<dir>/<file>`: each hosted code file as served, at the same relative path as on the site: https://aeb.win.tue.nl/codes/cwc/d10/a47.10.8.798H is `cwc/d10/a47.10.8.798H` here.
- `INDEX.tsv`: one row per code file with its path, n, d, w, the current table value for that cell, and its sha256.
- `LAST_MODIFIED.txt`: the Last-Modified header of the page and the time it was fetched (UTC).

The copy is refreshed about hourly. A file that is no longer linked from the page stays here. A link that the site answers with an error is not copied.

The original site is authoritative. If this copy and the site differ, use the site.

There is no license file, because the content is not ours to license.

To have anything removed, open an issue in this repository.
