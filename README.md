<<<<<<< HEAD
# nalinnama
Personal Blog
=======
# Nalin Nama

The source code for [nalinnama.com](https://nalinnama.com), built with [Astro](https://astro.build/). The finished site is static: fast, inexpensive to host, and entirely controlled by this repository.

## Run it locally

```sh
npm install
npm run dev
```

Open the local URL Astro prints. Before publishing a change, check it with:

```sh
npm run build
```

## Publish an essay

1. Duplicate `src/content/essays/_template.md`.
2. Rename it to a short URL-friendly name, such as `learning-to-notice.md`.
3. Fill in the title, description, and date at the top.
4. Paste the essay below the second `---` line and set `draft: false`.
5. Commit and push. Cloudflare Pages will publish it automatically.

Google Docs formatting does not copy perfectly into Markdown. Plain paragraphs paste cleanly. Use these markers for structure:

```md
## Section heading

**bold words** and *italic words*

> A quotation

[link text](https://example.com)
```

### Images

Put an image in `public/media`, then add this to the essay:

```md
![A useful description of the image](/media/my-image.jpg)
```

Keep images under about 2 MB where practical. JPG or WebP works well for photos; PNG is best for graphics needing transparency.

### Video

For a small self-hosted video, put an MP4 in `public/media` and use HTML inside the Markdown essay:

```html
<video controls playsinline>
  <source src="/media/my-video.mp4" type="video/mp4" />
</video>
```

Large videos are better uploaded to YouTube or Vimeo and embedded, so the website repository stays light.

## Structure

- `src/content/essays/` — the writing
- `src/pages/` — homepage, about page, and essay route
- `src/layouts/` — shared site shell and styles
- `public/media/` — images and small videos

Everything here is editable. There is no proprietary site builder or GoDaddy template involved.
>>>>>>> origin/main
