# Change the board logo

The logo is shown in the header of the forum, in the email templates and in the RSS / Atom feeds.

## Upload a logo (4.2.0+)

1. Go to **Admin > Settings > Board Settings** and click **Upload logo** next to **Board Logo**.
2. Choose the **Logo image**: a PNG, JPG, GIF, WebP or SVG image, at most 5 MB and 5000 x 5000 pixels.
3. Host admins can also check **Create the favicon and the app icons from this logo** and choose a **Background** color (see below).
4. Click **Upload logo**.

The image is saved in the `images/Logos` folder (see below) with a safe file name and becomes the logo of the board at once. The forum checks the format from the content of the file, not from its name.

An SVG logo is cleaned before it is saved: the drawing is built again from the elements and attributes of drawings only. Scripts, event attributes like `onload`, links to other files or to `javascript:`, `foreignObject`, animations, CSS `@import` and URLs to other files, comments and the DTD are left out; images inside the SVG are only kept as embedded PNG, JPEG, GIF or WebP. SVG files are served with a `Content-Security-Policy` without scripts.

## Favicon and app icons (4.2.0+)

The favicon, the Apple touch icon, the icons of the web manifest and the 40 start screens of the installed app (PWA) are in the folder `wwwroot/assets`. Host admins can create all of them from the logo:

- when uploading a new logo (see above), or
- with **Create app icons** next to **Board Logo**, from the current logo without uploading it again.

The empty border of the logo is cut off, and the icons get the chosen background color (a preview shows the icon). The links of the icons get a version (`?v=...`), so the browsers load the new icons. The icons are used by the whole site, so all boards get them.

The icons can't be created from an SVG logo (the dialog says so): upload the logo as PNG, JPG, GIF or WebP first.

## A logo for the dark mode (4.2.0+)

To show another logo in the dark mode, put a second image next to the board logo in the `images/Logos` folder and add `-dark` to its name: for `MyLogo.png` the dark logo is `MyLogo-dark.png`. Both files need the same file type. The forum shows it while the dark mode is on; the dark logo is not listed in **Board Logo**.

## Copy the logo yourself

1. Copy your logo into the `wwwroot/images/Logos` folder of the forum.
   * With [`MultiBoardFolders`](BoardConfiguration-Settings#files-and-folders) the folder is `wwwroot/[BoardID]/images/Logos`.
   * With [`StaticFilesRoot`](BoardConfiguration-Settings#files-and-folders) (e.g. integrated as an area) the folder is `wwwroot/[StaticFilesRoot]/images/Logos`.
2. Go to **Admin > Settings > Board Settings** and select the logo in **Board Logo**. The list shows all images in the `Logos` folder.

> [!NOTE]
> YAF.NET v3: the folder is `Images\Logos` in the forum root.
