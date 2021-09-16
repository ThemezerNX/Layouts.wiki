# Example of a Layout Submission

1. [Fork the repository](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/cloning-and-forking-repositories-from-github-desktop).
2. Go to the correct ['target filename'](Submitting-Layout.md) your layout is for.
3. Create a folder with the name of your layout, enter it.
4. Copy the layout JSON file to your layout folder as `layout.json`.  
   Also copy the common JSON (if you have one) as `common.json`
6. Create a `details.json`, paste the following contents **and fill in your own**:

```json
{
	"name": "<The name of your layout>",
	"description": "<A description of what your layout looks like or whatever>",
	"creator_id": "<your creator ID (the ID in the url when you go to your profile on Themezer)>",
    "color": "#<a hex color code. this is not required>"
}
```

8. Create a layout overlay by following the ['Creating Overlays' guide](Creating-overlays) and save it as `overlay.png` in your layout folder.

_If with the above instructions, you're still not sure what to do, dm me (Migush#4096) on Discord._