An overlay is a transparent PNG of a layout: everything the layout draws, without a background. The website draws it
over the Switch's default background, or over a theme's own background, to preview the layout. Every layout has two:
`overlay-dark.png` and `overlay-light.png`, one per Switch system theme.

**You don't need to make overlays.** They're rendered by Themezer's renderer, from the console's own menu files:

- **On a pull request**, the workflow renders the overlays of every layout you add or change. On a pull request from a
  branch of this repository it commits them to that branch; on a pull request from a fork they're attached to the
  workflow run instead.
- **On every push to `master`**, the deploy workflow renders the overlays of every changed layout before Themezer imports
  the commit.

A layout's overlays are rendered again whenever its `layout.json`, `common.json` or `details.json` changes. Option
previews aren't stored in the repository: the website renders them when someone picks an option.

## Rendering locally

To see the overlays before you open a pull request, run this in your checkout:

```sh
bun install
bun run overlays master     # the layouts you changed since master, and any layout without overlays
bun run overlays            # every layout (slow: the API renders 60 overlays a minute)
```

The script sends the layout JSON to the Themezer API, which renders it. It needs an internet connection and nothing else.
