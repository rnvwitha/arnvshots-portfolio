# ARNVSHOTS / Volume 01

Static, responsive photography portfolio. No dependencies, build step, analytics or backend. Open `index.html` in a browser. For GitHub Pages, upload the contents of this folder to a repository and choose the branch/root as your Pages source.

## Add photographs
Copy additional images into `assets/`, then add objects to the `photos` array near the bottom of `index.html`. Example:

```js
{file:'new-photo.jpg',title:'New frame',category:'Street',alt:'A description of the image',ratio:'4/3'},
```

Use the actual width/height ratio to preserve framing. Categories and counts update automatically. To change the featured photos, update the three hero image paths in the HTML and the `featured` array in the script. The viewer uses the full available image without cropping.

The loader uses animated inline vector camera equipment. Heading hover effects are enabled for fine pointers and respect reduced-motion preferences. The archive uses spacious two-column layouts and a single column on smaller screens. The sample titles, categories and biography are editorial suggestions; edit them to match your own voice. Only the eight photographs supplied in the chat are included. Review permission for any recognizable people before publishing. No personal contact details besides the supplied Instagram handle are included.
