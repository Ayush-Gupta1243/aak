ADK - New Portrait Files

Files:
- portrait-data.js: generated ASCII portrait data for the uploaded photo. This is the runtime file that must replace the old portrait-data.js.
- source.png: upright, cropped, transparent 678x403 source aligned to the generated data. Optional for runtime, but included as the matching source reference.
- portrait_ascii_preview.png: static visual preview of the generated ASCII cell map.

Upload portrait-data.js to the repository root, replacing the old file.
The existing index.html and wallpaper.js already load this filename, so no code changes are needed.
Then allow Vercel to deploy the new GitHub commit and hard-refresh the site.
