**English** | [日本語](README.ja.md)

# Web Image Adapter

Handles web bookmarks that point straight to an image file. The thumbnail is made from the image itself, and the bookmark opens as an image in the viewer.

## What it does

- Recognizes bookmark URLs that end in `.jpg` `.jpeg` `.png` `.gif` `.webp` `.avif` or `.bmp` (a `?…` or `#…` at the end is ignored)
- Creates the thumbnail from the image at that URL
- Marks the bookmark as an image, so the viewer shows it as one

## How to use

Register the image URL with the Web bookmark button in the icon panel, as you would any other page. Nothing else is needed.

## Good to know

- URLs that don't end in an image file extension (for example, image pages on social media) are left as regular web bookmarks.

## Source

Start with `manifest.json` and `plugins/main.js`.
