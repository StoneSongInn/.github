# .github

The public front page of [StoneSongInn](https://github.com/StoneSongInn), and the files GitHub shows in every repository that doesn't have its own.

## The front page

- `profile/README.md` is the page GitHub shows on the organization's profile.
- `profile/assets/banner.svg` is the banner's source. After changing it, rebuild
  the PNG from that folder: `rsvg-convert -w 2560 banner.svg -o banner.png`

## The shared files

The contributing guide, the security policy, and the issue and pull request templates are copies. Change them in [StoneSongInn/workflows](https://github.com/StoneSongInn/workflows/tree/main/community), then run its `tools/sync.py` here.
