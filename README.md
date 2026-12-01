# Catppuccin for Pi

An unofficial [Catppuccin](https://catppuccin.com/) port for the [Pi coding agent](https://pi.dev/). Latte, Frappé, Macchiato, and Mocha are included, all with a Mauve accent. Tested with Pi 1.6.1.

## Install

Install from Git, replacing `OWNER` with the account hosting the repository:

```sh
pi install git:github.com/OWNER/pi-catppuccin
```

Or run `pi install .` from a local checkout. Open `/settings` in Pi and choose `catppuccin-latte`, `catppuccin-frappe`, `catppuccin-macchiato`, or `catppuccin-mocha` under **Theme**.

Pi can also follow your terminal’s light/dark appearance. For example, set this in your Pi settings:

```json
{
  "theme": "catppuccin-latte/catppuccin-mocha"
}
```

The main background remains your terminal’s default. Use a terminal theme that matches your chosen flavor for the intended contrast. Pi’s panels and HTML exports have their own Catppuccin backgrounds.

## Contributing

Install [Whiskers 2.10.0](https://github.com/catppuccin/whiskers/releases/tag/v2.10.0). Edit `pi.tera`, then run these commands from the repository root:

```sh
whiskers pi.tera
whiskers pi.tera --check
```

The template maps the official Whiskers palette to Pi’s theme roles. Commit the template and regenerated JSON together; don’t edit the generated files directly. CI checks for drift and validates the JSON against Pi 1.6.1’s theme schema. Whiskers is only needed for development.
