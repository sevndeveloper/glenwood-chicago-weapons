# Glenwood Chicago — Weapon Showcase

A responsive, static weapon gallery for your FiveM community. Built with plain HTML, CSS and JavaScript, so it can be hosted free with GitHub Pages.

## Add your weapon images

1. Open `assets/weapons/`.
2. Add your transparent PNG weapon renders or other image files.
3. Open `script.js` and add an entry to the `weapons` array:

```js
{
  name: "Glock 48",
  category: "Pistols",
  image: "assets/weapons/glock-48.png",
  description: "Custom Glock 48 featured in Glenwood Chicago."
}
```

The image path and filename must match exactly, including uppercase/lowercase letters.

Supported categories: `Pistols`, `SMGs`, `Assault Rifles`, `Shotguns`, `Snipers`, `Melee`.

## Customize the Discord link

In `index.html`, find `https://discord.gg/REPLACE-ME` and replace it with your Glenwood Chicago Discord invite.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `glenwood-weapon-showcase`.
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root, not inside another folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then save.
6. GitHub will provide your public website URL after it finishes publishing.

No build tools or paid hosting are required.
