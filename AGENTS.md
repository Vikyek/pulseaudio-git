# Agent & Developer Rules for pulseaudio-git

- **AUR Packaging Sync**: Regenerate `.SRCINFO` with `makepkg --printsrcinfo > .SRCINFO` whenever `PKGBUILD` is updated.
- **Build Artifacts**: Keep `src/`, `pkg/`, `pulseaudio/`, `*.pkg.tar.*`, and local `0001-*.patch` files untracked per `.gitignore`.
- **Upstream**: PulseAudio source is fetched from `https://gitlab.freedesktop.org/pulseaudio/pulseaudio.git`.
