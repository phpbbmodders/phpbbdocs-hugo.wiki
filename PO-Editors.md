# PO Editors

Every `.po` catalog in `phpbbdocs-languages` is plain text (gettext
format), so a plain text editor works fine. These dedicated editors
add PO-aware conveniences: fuzzy/untranslated filtering, side-by-side
source/target view, and catching syntax errors before you commit.

- **[Poedit](https://poedit.net/)** — the most common choice. Free
  tier covers everything needed here (side-by-side editing,
  translation memory, warns on fuzzy/untranslated entries before you
  save). Windows, macOS, Linux.
- **[Lokalize](https://apps.kde.org/lokalize/)** — KDE's translation
  editor. Linux-native, also has a translation-memory database and a
  glossary feature useful for keeping terminology consistent across a
  long catalog like `events_list.po`.
- **[Gtranslator](https://gitlab.gnome.org/GNOME/gtranslator)** —
  GNOME's equivalent to Lokalize. Similar feature set, GTK interface.
- **[OmegaT](https://omegat.org/)** — a fuller CAT (computer-assisted
  translation) tool, not PO-specific. More setup than the three above,
  worth it mainly if you're translating multiple files at once and
  want cross-file translation memory.
- **[POEditor](https://poeditor.com/)** — web-based, no install.
  Import a `.po` file, edit in the browser, export the result. Useful
  if you'd rather not install anything locally, though the desktop
  editors above are simpler for a one-off contribution.

Whichever you use, the actual requirement is just a syntactically
valid `.po` file when you're done. `./translations.sh check <lang>` /
`devdocs-check <lang>` (see [Script Reference](Script-Reference))
validates that either way, tool-agnostic.

See [Translator Workflow](Translator-Workflow) for what to actually do
with one of these once it's open.
