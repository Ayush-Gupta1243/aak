ADK - Checked Project Package

Runtime files:
- index.html
- styles.css
- wallpaper.js
- portrait-data.js

Reference files:
- source.png (processed crop used to generate the portrait data; not loaded by the runtime)
- portrait_ascii_preview.png (static preview)

The runtime loads portrait-data.js followed by wallpaper.js from index.html.
The generated portrait-data.js matches the data fields consumed by wallpaper.js.
No framework build command is required for this static project.

For Vercel, import this folder/repository as a static site. Leave the Build Command blank; the Output Directory can be the project root (.).
