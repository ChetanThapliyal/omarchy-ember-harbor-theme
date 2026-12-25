# Ember Harbor for Omarchy

Ember orange on near-black warm stone. A dark theme about a container port at night: quiet water, stacked steel, and one light left on.

![Ember Harbor: Neovim, a terminal and btop over the harbor wallpaper](preview.png)

## Install

```sh
omarchy theme install https://github.com/ChetanThapliyal/omarchy-ember-harbor-theme
```

Switch wallpapers with `omarchy theme bg next`.

You can also install it by name from the [theme store](https://themes.omarchy.org) with `omarchy theme install ember-harbor`. Store installs get the same palette, wallpapers and gradient borders, but Omarchy generates the bar, menu and btop styling itself. Use the URL above for the tuned versions described below.

## Details

- **Borders:** the active window carries an orange, amber and rose gradient. Inactive windows fade into the stone. Menus, notifications, bar dropdowns and the volume popup share the gradient.
- **Depth:** the bar is darker than the windows, and menus, notifications and popups sit slightly above them.
- **Selection:** menus and the launcher mark the current row with an ember tint.
- **btop:** every load graph runs from amber through orange to rose. Free and available memory stay stone.
- **Login:** the boot splash and login screen have their own darker background and ember accent.

![The Omarchy menu in Ember Harbor](assets/menu.webp)

## Wallpapers

![The eight wallpapers](assets/wallpapers.webp)

| File | Scene |
| --- | --- |
| `1-harbor` | Five gantry cranes and two container ships against the last light. |
| `2-lighthouse` | A lamp on the cliffs, with fog rolling in below. |
| `3-one-running` | A wall of containers, exactly one of them running. |
| `4-passage` | A single ship crossing open water at night. |
| `5-current` | A ribbon of orange, amber and rose. |
| `6-launch-pad` | Photo: Launch Pad 39A against a deep red sunset. |
| `7-orbital-sunrise` | Photo: sunrise seen from the International Space Station. |
| `omarchy` | The Omarchy wordmark in the theme's gradient. |

All eight are 3840 × 2160 WebP. Scenes 1 to 5 were generated with Google's Gemini image model for this theme, then upscaled with waifu2x. The wordmark is Omarchy's own logo, recolored.

The two photos are courtesy of NASA, cropped and resized: [KSC-08pd3185](https://images.nasa.gov/details/KSC-08pd3185) and [iss065e013242](https://images.nasa.gov/details/iss065e013242). NASA does not endorse this theme, and the photos are not covered by its MIT license.

## Palette

| Role | Hex | Role | Hex |
| --- | --- | --- | --- |
| Background | `#1c1917` | Foreground | `#d6d3d1` |
| Accent | `#fb923c` | Orange | `#ea580c` |
| Red | `#fb7185` | Yellow | `#fbbf24` |
| Green | `#a5d6b4` | Cyan | `#6faaa0` |
| Blue | `#8fb0c6` | Magenta | `#b995b8` |

Body text has a contrast ratio of 11.7:1, and comments stay above 4.5:1. Orange and yellow, and red and green, were chosen to stay distinguishable with red-green color blindness. The colors come from [Chetan Thapliyal](https://github.com/ChetanThapliyal)'s portfolio: orange leads, and the cooler tones stay in the background.

## License

[MIT](LICENSE)
