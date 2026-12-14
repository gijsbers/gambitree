# Gambitree project site

This static site uses plain HTML and CSS. It has no build step or external runtime dependencies.

## Preview locally

From the repository root, run:

~~~sh
python3 -m http.server 8000 --directory docs
~~~

Then open http://localhost:8000/.

## Publish with GitHub Pages

In the repository on GitHub, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select the repository's default branch (currently master in this checkout) and the /docs folder, then save. GitHub Pages will publish the site at https://gijsbers.github.io/gambitree/.

The .nojekyll file keeps Pages from applying Jekyll processing.

## Images

The hero uses the supplied Gambitree application screenshot at images/gambitree-screenshot.png. The image includes Cburnett pieces; preserve the artwork credits and notices in third-party-notices.html.
