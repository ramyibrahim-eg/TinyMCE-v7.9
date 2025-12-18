# TinyMCE 7.9 CDN Demo

![Screenshot](./Screenshot.png)

A lightweight demo of TinyMCE 7.9 wired with vanilla JavaScript. This README provides ready-to-use CDN links (jsDelivr, raw.githubusercontent, rawcdn.githack) and clear plugin explanations.

## CDN script options

Use one of the following `<script>` tags (only one at a time):

- jsDelivr (recommended for cache + speed)

```html
<script src="https://cdn.jsdelivr.net/gh/ramyibrahim-eg/TinyMCE-v7.9/tinymce/tinymce.min.js"></script>
```

- raw.githubusercontent.com (direct raw from GitHub)

```html
<script src="https://raw.githubusercontent.com/ramyibrahim-eg/TinyMCE-v7.9/main/tinymce/tinymce.min.js"></script>
```

- rawcdn.githack.com (CDN layer over raw GitHub)

```html
<script src="https://rawcdn.githack.com/ramyibrahim-eg/TinyMCE-v7.9/main/tinymce/tinymce.min.js"></script>
```

> Tip: Keep the directory structure when pushing to GitHub so these paths stay valid.

## Plugin quick reference

- `advlist`: Enhanced ordered/unordered lists.
- `autolink`: Auto-detect and link URLs as you type.
- `lists`: Core list controls.
- `link`: Insert/edit links.
- `image`: Insert/edit images.
- `charmap`: Special characters palette.
- `preview`: Open a preview window.
- `anchor`: Add anchor targets in the page.
- `searchreplace`: Find/replace dialog.
- `visualblocks`: Show block-level outlines.
- `code`: View/edit HTML source.
- `fullscreen`: Toggle full-screen editing.
- `insertdatetime`: Insert date/time stamps.
- `media`: Embed media (audio/video/iframe).
- `table`: Insert and edit tables.
- `wordcount`: Word/character count.

## How to use (developer steps)

1. Choose one CDN `<script>` tag from the list above (jsDelivr recommended).
2. Add your `<textarea class="tinymce">` elements; use `data-tinymce-direction="rtl"` for RTL when needed.
3. Include the init script (sample below) and adjust options (toolbar/plugins/style) as needed.
4. For production, pin to a tag/commit on the CDN URL to avoid unexpected upgrades.

## Run locally (for testing)

- Easiest: open `index.html` directly in your browser (CDN requires internet).
- Or serve the folder with any static server of your choice (e.g., VS Code Live Server, `npx serve`, nginx, etc.). Avoid committing `index.html` if it is only for experiments.

## Fully commented init example

```html
<textarea class="tinymce" data-tinymce-direction="rtl">مرحبا</textarea>
<script src="https://cdn.jsdelivr.net/gh/ramyibrahim-eg/TinyMCE-v7.9/tinymce/tinymce.min.js"></script>
<script>
  (function () {
    "use strict";

    // Initialize one editor instance
    function initEditor(textarea) {
      // Read direction from data attribute; default to LTR
      const dir = textarea.dataset.tinymceDirection === "rtl" ? "rtl" : "ltr";

      tinymce.init({
        target: textarea, // Bind TinyMCE to this textarea
        height: 400, // Editor height in pixels
        menubar: true, // Show menu bar
        branding: false, // Hide TinyMCE branding footer
        directionality: dir, // rtl or ltr per textarea
        license_key: "gpl", // GPL use
        plugins: [
          // Enabled plugins with brief purpose
          "advlist",       // richer ordered/unordered lists
          "autolink",      // auto-detect and link URLs as you type
          "lists",         // core list controls
          "link",          // insert/edit hyperlinks
          "image",         // insert/edit images
          "charmap",       // special characters palette
          "preview",       // preview dialog
          "anchor",        // page anchors
          "searchreplace", // find/replace dialog
          "visualblocks",  // show block outlines
          "code",          // HTML source view
          "fullscreen",    // full-screen editing
          "insertdatetime",// insert date/time
          "media",         // embed audio/video/iframe
          "table",         // insert/edit tables
          "wordcount",     // word/character counts
        ],
        toolbar:
          "undo redo | formatselect | bold italic underline strikethrough | " +
          "alignleft aligncenter alignright alignjustify | " +
          "bullist numlist outdent indent | link image media | " +
          "forecolor backcolor removeformat | code",
        automatic_uploads: false, // Disable automatic uploads
        paste_data_images: false, // Block pasted inline images
        image_uploadtab: false, // Hide image upload tab
        media_live_embeds: true, // Allow live media previews
        content_style:
          `body { font-family: 'Cairo', sans-serif; font-size: 14px; direction: ${dir}; }\n` +
          `img { max-width: 100%; height: auto; }\n` +
          `iframe { max-width: 100%; }`,
        setup(editor) {
          // Remove promo banner after init
          editor.on("init", () => {
            document
              .querySelectorAll(".tox-promotion")
              .forEach((el) => el.remove());
          });
        },
      });
    }

    // Auto-init all textareas with class "tinymce" on DOM ready
    document.addEventListener("DOMContentLoaded", () => {
      document.querySelectorAll("textarea.tinymce").forEach(initEditor);
    });
  })();
</script>
```
