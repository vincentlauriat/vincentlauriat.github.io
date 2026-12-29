# Do It Remotely: public pages

Served from this site because the app's own repository is private.

- **Presentation, support and marketing URL:** https://vincentlauriat.github.io/DoItRemotely/
- **Privacy policy:** https://vincentlauriat.github.io/DoItRemotely/privacy.html

`index.html` is generated: edit `monograph.json`, then run
`python3 tools/monograph/build.py DoItRemotely/monograph.json -o DoItRemotely/index.html`.
`privacy.html` is edited by hand.

Both addresses are declared in App Store Connect: do not rename this folder or `privacy.html`.
If the app repository ever turns GitHub Pages on, its site takes over this path; delete this folder then.
