# Profile builder

`build.py` draws every animated SVG in `../assets` that the profile README shows.

```bash
python3 tools/build.py            # rebuild every card
python3 tools/build.py --stats    # refresh only the live stats card
```

It uses the Python standard library only. Set `GITHUB_TOKEN` (or `GH_TOKEN`) so the stats card can fetch live numbers.

## Editing

- Text, tech stack and projects live in the `CONFIG` block at the top of `build.py`.
- Source artwork is in `tools/art/`.
- After changing the look, bump `ASSET_VERSION` and update the file names in the root `README.md`, so GitHub drops its cached images.

The Spider-Sense workflow refreshes the stats card once a day.
