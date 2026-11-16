A layout is a folder with your layout JSON and a few details.

# Structure

```
targets
└── 📂 [menu *]
    └── 📂 [layout name *]
        ├── 📄 details.json *
        ├── 📄 layout.json *
        ├── 📃 common.json
        ├── 🖼️ overlay-dark.png    (rendered for you)
        ├── 🖼️ overlay-light.png   (rendered for you)
        └── 📁 options
```

## 📂 menu

_These folders already exist._

- `ResidentMenu` (Home Menu)
- `Entrance` (Lock screen)
- `Flaunch` (All Software)
- `Set` (Settings)
- `Notification` (News)
- `Psl` (Player Select)
- `MyPage` (User Page)

Each menu also has a `Default` folder for its stock layout and a `_GLOBAL` folder for
[options that work with every layout](Submitting-an-Option) of that menu. Don't add layouts to either of them.

### 📂 layout name

The folder name is the layout's name on the website. Don't put the menu's name in it: the website shows the menu already.

#### 📄 details.json

```json
{
    "description": "A short description of your layout",
    "creatorUuid": "your Themezer user UUID"
}
```

- `description`: a short description of what your layout looks like. Markdown and links work.
- `creatorUuid`: your Themezer user UUID. To find it, log in on [themezer.net](https://themezer.net/), open your
  browser's developer tools on the Network tab, reload the page and look for a `/graphql` request whose response contains
  `"me"`: the `uuid` next to your username is yours.
- `uuid`: added automatically. Don't add it yourself.

#### 📄 layout.json

The layout JSON you use in your themes, saved as `layout.json`. The repository removes the `ID`, `PatchName` and
`TargetName` fields: Themezer fills them in from the folder and menu names.

#### 📃 common.json (optional)

Only for the Home Menu (`ResidentMenu`). The common layout changes the footer: its button texts and icons, the line and
the controller icon. Common layouts don't support options.

#### 🖼️ overlay-dark.png and overlay-light.png

The previews of your layout on the website, one per Switch system theme. You don't make these:
[they're rendered for you](Creating-Overlays).

#### [📁 options (optional) ➡](Submitting-an-Option)

The options people can pick for your layout on the website.

# Submission example

_Look at the layouts already in the repository for more examples._

1. [Fork the repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo).
2. Open the folder of the menu your layout is for, for example `targets/ResidentMenu`.
3. Create a folder with the name of your layout.
4. Save your layout JSON in it as `layout.json`, and your common JSON (if you have one) as `common.json`.
5. Create a `details.json` with your description and creator UUID, as shown above.
6. Optionally, check your submission locally: run `bun install` and then `bun run test`.
7. Open a pull request. The workflow checks your layout and adds its overlays.
