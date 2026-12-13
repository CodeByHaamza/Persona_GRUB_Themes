## Summary

<!-- Describe what this pull request changes or adds (theme, installer fix, docs, etc.). -->

## Related issue / source

<!-- Link the issue (e.g. Fixes #123) and, for a new theme, include the link to the official All-Out Attack finisher image. -->

## Checklist

- [ ] For a new theme: uses an **official All-Out Attack finisher image** (no fan art) with source link
- [ ] Follows the existing `themes/<game>/<character>/` structure and includes a preview in `previews/`
- [ ] `python3 -m unittest discover -s tests -v` passes
- [ ] `python3 tools/check_contrast.py`, `python3 tools/recolor_icons.py --check`, `python3 tools/fix_aspect.py --check`, and `python3 tools/add_scrollbar.py --check` pass
- [ ] Updated `README.md` / `SOURCES.md` / `ROADMAP.md` if needed (and ran `python3 tools/readme_assets.py` when adding themes)
- [ ] Followed [CONTRIBUTING.md](../CONTRIBUTING.md)
