# Raven Investigator

An editable, offline-friendly case dossier by **Raven's Claw**. It is a single HTML file: no install, no server.

- **Open the editor:** https://ravensclawbd.github.io/raven-investigator/
- Fill in the title, subject profile, case log (photos, evidence files, links) and the strategy boxes.
- Everything autosaves in *your browser* (localStorage) on the device you use. The online copy and a downloaded copy do **not** share saved data. Use **Export JSON / Import JSON** to move or back up a dossier.
- **Create → PDF** opens the print dialog (choose *Save as PDF*). **Create → HTML** downloads a read-only, shareable page of the dossier with all images and evidence embedded.

## Sharing generated dossiers (`cases/`)

If a GitHub token is saved in the page's **GitHub sharing** panel, every generated HTML is also uploaded to `cases/` in this repo and the page shows a link like:

`https://ravensclawbd.github.io/raven-investigator/cases/<case-title>-<YYYY-MM-DD>.html`

GitHub Pages can take a minute or two to publish a new file.

> **This repo is public.** Anyone with a link to a file in `cases/` can read it (the files are marked `noindex`, but they are not private). Only upload what you are happy to share. To take a dossier down, delete its file from `cases/`.

### Making the token (one time)

1. Sign in to GitHub as **RavensClawBD** and open <https://github.com/settings/personal-access-tokens/new>.
2. Name it (for example *Raven Investigator*) and pick an expiry date.
3. **Resource owner:** RavensClawBD. **Repository access:** *Only select repositories* → `raven-investigator`.
4. **Repository permissions → Contents:** *Read and write*. Leave everything else off.
5. Generate the token, copy it (it starts with `github_pat_`) and paste it into the page's **GitHub sharing** panel, then press *Save settings* and *Test connection*.

The token is stored only in that browser's localStorage. It is never included in Export JSON files or generated HTML, and you can remove it with *Clear token*.

## Files

- `index.html`: the editor (all fields empty).
- `cases/`: generated dossiers.
