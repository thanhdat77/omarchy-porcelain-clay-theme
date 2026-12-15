# Porcelain & Clay

A warm, contrast-tuned light theme for [Omarchy](https://omarchy.org): porcelain surfaces, terracotta primary accents, beige-clay subtle borders, and smoky ceramic-blue icon details.

![Generated desktop preview of Porcelain & Clay](preview.png)

*Generated with Omarchy's theme preview tool; not a screenshot of a live session.*

## Install

On an up-to-date Omarchy installation:

```sh
omarchy theme install https://github.com/thanhdat77/omarchy-porcelain-clay-theme.git
```

Select it again later with:

```sh
omarchy theme set porcelain-clay
```

Back up an existing custom theme with the same name before installing.
All application and terminal colors are generated natively by Omarchy from [colors.toml](colors.toml)—no custom terminal overrides, fonts, keybindings, plugins, or startup scripts are shipped.

## Palette

![Porcelain & Clay palette](docs/palette.svg)

### UI roles

| Role | Color | Notes |
| --- | --- | --- |
| Primary accent · Terracotta | `#9E5A3C` | 5.04:1 on background — primary anchor |
| Soft accent · Beige clay | `#B59B80` | Subtle / inactive border & decorative details |
| Secondary · Smoky ceramic blue | `#546E7A` | 5.16:1 — icon details & dark-fill badges |
| Porcelain background | `#FAFAF7` | Primary canvas |
| Cream porcelain · Surface 1 | `#F2EFE9` | Bar / sidebar / chrome depth |
| Light clay · Surface 2 | `#E5DFD5` | Cards / elevated surfaces |
| Charcoal text | `#2E2A26` | 13.6:1 on background |
| Warm stone · Muted | `#7A7066` | 4.63:1 on background |
| Cursor · Terracotta | `#9E5A3C` | 5.04:1 |
| Warm selection | `#E8DFD3` | 10.8:1 with primary text |

### Terminal ANSI (0–15)

| Color | Normal (0–7) | Bright (8–15) |
| --- | --- | --- |
| Black / Gray | `#2E2A26` | `#7A7066` |
| Red | `#B84A39` | `#A13828` |
| Green | `#4E7A5B` | `#3B6B49` |
| Yellow / Ochre | `#946728` | `#805519` |
| Blue | `#3B668C` | `#2A547A` |
| Magenta | `#8C5675` | `#7A3F61` |
| Cyan | `#367373` | `#266161` |
| White (light-safe) | `#575049` | `#2E2A26` |

> Omarchy's built-in templates map neutral terminal slots and cursor through semantic roles (`background`, `foreground`, `muted`, `bright_foreground`) automatically when applying `colors.toml`.

## Preview locally

```sh
omarchy agent look theme . --out /tmp/porcelain-clay-preview.png
xdg-open /tmp/porcelain-clay-preview.png
```

## Wallpaper and credits

Includes three AI-generated wallpapers—an astrolabe, a celestial orrery, and a winding road at dawn—provided by the maintainer and exported to metadata-free JPEGs. See [ATTRIBUTION.md](ATTRIBUTION.md).

| Astrolabe | Celestial orrery | Dawn road |
| --- | --- | --- |
| ![Astrolabe wallpaper](backgrounds/1-porcelain-astrolabe.jpg) | ![Celestial orrery wallpaper](backgrounds/2-celestial-orrery.jpg) | ![Road at dawn](backgrounds/3-dawn-road.jpg) |

Theme configuration is [MIT-licensed](LICENSE). Wallpaper and preview artwork are [CC BY 4.0](LICENSE-ARTWORK.md).

An independent community theme, not an official Omarchy project.
