# 88×31 Button Archive

A browsable archive of classic **88×31 web buttons** — the compact graphic badges used across personal websites, fan pages, webrings, and the early web.

This repository preserves and organizes a downloaded collection for easier browsing and reference. It is an independent mirror, not the original 88x31.nl website.

## Original collection & attribution

The collection in this repository was downloaded from the ZIP archive offered on **[88x31.nl](https://www.88x31.nl/)**.

- Original collection website: [88x31.nl](https://www.88x31.nl/)
- Download page: [88x31.nl/download.html](https://www.88x31.nl/download.html)
- Website attribution: **Paulus Hollander** (credited on the original website; download page last updated 1 April 2023).

The original website also points visitors to other 88×31 collections as sources for building collections. Therefore, the individual graphics may come from many different creators and sources. We do not have verified creator, source, or license metadata for every file in this archive.

**Thank you to Paulus Hollander and the creators and collectors whose work helped preserve this piece of web culture.** This acknowledgment credits the source of the downloaded archive; it does not imply that Paulus Hollander created every button or owns the rights to every image.

## Browse the archive

Images are organized by the first character of their filename:

| Directory | Contents |
| --- | --- |
| `0-9/` | Filenames beginning with a number |
| `A/`–`Z/` | Filenames beginning with the corresponding letter |
| `_other/` | Filenames beginning with punctuation or other characters |

Supported image formats include GIF, PNG, JPG, JPEG, WebP, SVG, and AVIF.

## Use an image

You can link directly to an image using its GitHub raw URL:

```html
<a href="https://example.com">
  <img
    src="https://raw.githubusercontent.com/Sandipeyy/88x31/main/A/example.gif"
    width="88"
    height="31"
    alt="Description of the button"
  >
</a>
```

Replace the example folder and filename with the actual path. Not every file is guaranteed to be exactly 88×31 pixels. Paths may change if the archive is reorganized.

## Add more buttons

To add a batch of images, upload a ZIP archive to the repository root. The GitHub Actions workflow extracts supported image files, sorts them into the matching folders, and commits the organized files.

Only upload material you have the right to contribute. Keep any available source, creator, and license information with your contribution.

## Copyright, reuse & takedown requests

This repository is an archival collection, **not a claim of ownership over the individual graphics**.

- Copyright and other rights remain with the respective creators or rights holders unless a specific asset is clearly marked otherwise.
- A file being present here does not mean it is public domain, open source, or free for unrestricted reuse.
- The repository does not grant a blanket license to the image collection.
- Before reusing an image, locate its original source and check the creator's terms or license. Seek permission when required.
- If you know the creator or original source of a button, contributions that add accurate attribution are welcome.
- If you are a rights holder and believe an image needs correction, attribution, or removal, please open an issue with the file path and relevant information.

Where an individual asset includes its own license or attribution notice, that information should be preserved and followed. If you cannot verify the rights for an image, do not assume permission to reuse it.

## Repository code & automation

The scripts and GitHub Actions workflows used to organize this repository are separate from the archived images. No license is granted here for third-party artwork. Any future license for original repository code should be understood to cover only that code, not the collected graphics.

---

Maintained by [Sandipeyy](https://github.com/Sandipeyy). Independent archive; not affiliated with or endorsed by 88x31.nl.
