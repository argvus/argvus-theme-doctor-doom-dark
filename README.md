# Doctor Doom Dark theme for ARGVUS

ARGVUS Dark theme, `doctor-doom-dark`, with its Sticky and Float layouts.

## Theme identity

| Field | Value |
| --- | --- |
| Theme ID | `doctor-doom-dark` |
| Display name | Doctor Doom Dark |
| Mode | `dark` |
| Package | `argvus-theme-doctor-doom-dark` |
| Default wallpaper | `/usr/share/backgrounds/argvus/art/dark/doctor-doom-0-dark.jxl` |

The theme is `src/usr/share/argvus/themes/doctor-doom-dark/theme.toml`: its name,
category, wallpaper and palette. Every component of the desktop renders its
files from that palette when the theme is applied, so the manifest and the
wallpaper are the whole package.

The palette pairs deep green-black (`#0B1410`) with cool silver text
(`#E0E8E2`) and a vivid green highlight (`#4ADE80`). The package includes
all twelve supplied JPEG XL wallpapers. `doctor-doom-0-dark.jxl` is the default.
The other eleven are listed in `wallpapers` and appear in the theme’s collection
in ARGVUS Wallpapers when the Arch package is installed.

## Working on the theme

```sh
make check     # render every component in both layouts and report errors
make try       # install it as your own theme, then: argvus theme apply doctor-doom-dark
make untry     # remove that copy
make validate  # repository and packaging checks
make build     # build the package into build/dist/
make install   # install the package (sudo pacman -U)
```

Git installation reads the theme files from `src/`; `packaging/` is optional and only used to build Arch Linux packages. Publish this repository with its wallpaper. Users can install it with
`argvus theme install https://HOST/USER/argvus-theme-doctor-doom-dark.git`,
apply it with `argvus theme apply doctor-doom-dark`, and remove it with
`argvus theme uninstall doctor-doom-dark`. Installed themes appear in Custom themes.

See [DEVELOPMENT.md](DEVELOPMENT.md) for the build and release details.

## License

GPL-3.0-only. See [LICENSE](LICENSE).
