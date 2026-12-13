# Contributing to Persona GRUB Themes

Contributions are welcome! Fork the repository, create a branch from `main`, and open a pull request.

## The golden rule

> A character is added **only if an official All-Out Attack finisher image exists** for them (or for that outfit). No fan art, no made-up themes. Every new theme comes with a link to its source.

If you want to suggest a character without building the theme yourself, use the [Character request](https://github.com/CodeByHaamza/Persona_GRUB_Themes/issues/new?template=character_request.yml) issue template.

## Guidelines

1. **Follow the existing theme structure** under `themes/<game>/<character>/` (matching the existing `theme.txt`, fonts, background, and icons).
2. **Respect copyright and give credit**: link the official source of the artwork and document credits in `SOURCES.md` / `README.md` if applicable.
3. **Test themes before submitting** and add a preview image under `previews/<game>/`.
4. **Run the checks locally** before opening your pull request.

## Checks and tools

All CI checks run on Python 3.8 and 3.12 via `.github/workflows/tests.yml`:

```bash
# Unit tests (no external dependencies)
python3 -m unittest discover -s tests -v

# Lint (requires pyflakes)
python3 -m pyflakes install.py install_ui.py install_i18n.py tools tests

# Theme & asset checks (require Pillow)
python3 tools/check_contrast.py          # use --fix to adjust text colours
python3 tools/recolor_icons.py --check
python3 tools/fix_aspect.py --check
python3 tools/add_scrollbar.py --check

# Regenerate README visuals (requires Pillow and fontTools)
python3 tools/readme_assets.py
```

## Reporting bugs

For installer or boot issues, use the [Bug report](https://github.com/CodeByHaamza/Persona_GRUB_Themes/issues/new?template=bug_report.yml) template and include your distro, GRUB version, firmware mode, and `install.py --dry-run` output.
