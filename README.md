# CRediT Statement Generator

A free, browser-based tool for writing **CRediT (Contributor Roles Taxonomy)** authorship statements for manuscripts.

**Use it live:** https://iamcrazydoc.github.io/CRediT_statement_generator/

Built by Dr. Binoy V. Shah as a Soni Lab utility in the Program in Digital Medicine at UMass Chan Medical School.

## What it does

1. **Add contributors** one at a time, or paste a whole author list (one per line, or separated by commas or semicolons; add affiliations with `Name | Affiliation`).
2. **Assign roles** in a matrix of authors against the 14 CRediT roles. Click a cell to cycle through *Supporting*, *Equal* and *Lead*. Right-click a cell to clear it.
3. **Generate the statement** in one of three layouts: by author, by role, or compact. Choose how names appear (full name, J. Doe, Doe J, initials or last name only) and whether to show degrees.
4. **Export** by copying to the clipboard or downloading a `.txt` file, a Markdown table or the matrix as CSV.

The tool also lists all 14 role definitions for reference.

## Privacy

Everything runs in your browser. Nothing is uploaded, and your work is saved only in your browser's local storage, so it's still there when you come back.

## Run it yourself

It's a single file with no build step. Download `index.html` and open it in any modern browser, or host it on any static site.

## Reference

The role definitions are adapted from the NISO CRediT standard (ANSI/NISO Z39.104-2022). See [credit.niso.org](https://credit.niso.org).

## License

MIT. See [LICENSE](LICENSE).
