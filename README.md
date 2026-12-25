# Datamosher

A live datamosh tool in the browser. One clip's motion drags another picture's pixels, with six mosh types, a red, yellow and black collage layer, random pictures from a folder, a kick-drum trigger, video recording and PNG export.

It is one self-contained page: `index.html`. Netlify deploys this repo as-is (no build step; see `netlify.toml`).

Sample photos (coffee, moon, rocket) come from the scikit-image sample data.

The blank library card photo is AI-generated. The handwriting is Homemade Apple (SIL Open Font License), cut down to the digits.

## Viewer page

`/?watch=<name>` shows only the picture and a song, different on every play. It reads `shows/<name>/` (`show.json`, the song, photos and clips), which the tool's "Pack the show" button saves as one zip. `/?watch=preview` plays whatever is loaded in your own browser. To embed it, use an iframe with `allow="autoplay; fullscreen"`.
