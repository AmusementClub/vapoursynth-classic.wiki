Welcome to the vapoursynth-classic wiki!

# Branches
- Upstream tracking branches
  - `master` tracks https://github.com/vapoursynth/vapoursynth/tree/api3 (previously `master`)
  - `doodle1` tracks https://github.com/vapoursynth/vapoursynth/tree/master (previously `doodle1`)
- vs-c modification branches: all these branches are LGPL-v3 (for Apache 2 compatibility)
  - `master2` is vs-c.R54 (API3) development branch, which tracks changes from `master`
  - `doodle2` is vs-c.R55 (API4) development branch, which tracks changes from `doodle1`

# FAQ

1. Why relicense as LGPL v3?
Some necessary packages are Apache 2, e.g. ImageMagick, in order to legally link and distribute the resulting binaries, VS-C must use a license that is compatible with Apache 2, and unfortunately, LGPL v2.1 does not provide this, so we have to upgrade to v3, as allowed by the license header in the source files.