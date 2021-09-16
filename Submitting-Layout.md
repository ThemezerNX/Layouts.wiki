# Submitting a Layout

Submitting a layout is actually quite simple.  
Layout submissions work with the JSON format.

Below you can see a relevant part of the structure I showed you before:

## Structure

```
.
└── 📂 [target filename *]
    └── 📂 [layout name *]
        ├── 📃 common.json
        ├── 📄 details.json *
        ├── 📄 layout.json *
        ├── 🖼️ overlay.png *
        └── 📁 options
```

### 📂 target filename

_Note: all these folders already exist_

These are all supported menus. The 'target filename' folder may be called any of the following:

- `ResidentMenu` (Home Menu)
- `Entrance` (Lockscreen)
- `Flaunch` (All Apps)
- `Set` (Settings)
- `Notification` (News)
- `Psl` (Player Select)
- `MyPage` (User Page)

There also is a special folder (only used for [options](Submitting-Option)):

- `global`: items in here are available for all menus

### 📂 layout name

The name of this folder does not determine the name displayed on the website.

### 📃 common.json

Not required. Only applicable when your layout uses a custom common JSON. The common layout is used to modify the
footer, including button text/icons, the line and the controller icon. Only the `ResidentMenu` can have a `common.json`.

Note that the support for common layouts is quite basic: they do not support options.

### 📄 details.json

The `details.json` contains information to display on the website. You're allowed to edit the following fields:

```json
{
    "name": "",
    "description": "",
    "creator_id": "",
    "color": ""
}
```

- `name`: The name of the layout
- `description`: A short description of your layout
- `creator_id`: Your discord user id. You can find this by visiting [this page](https://themezer.net/me) on Themezer.
  The id will be displayed in the url. You must login **at least once** before submitting.
- `color`: A hex color to display behind the overlay (example: `#7ca982`)

## [Example ➡](Layout-Example)

I also recommend you to look at the files already in this repository.