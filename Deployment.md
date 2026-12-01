**This page is for system administrators.** You don't need your own server to use MicrobeTrace: open https://aaboyles.github.io/MicrobeTrace/ . It runs entirely in your browser, and your data never leaves your computer.

You might run your own copy to serve it on a network without internet access, or to pin a particular version.

MicrobeTrace is a static site: any web server can host it once it is built. The [README](https://github.com/aaboyles/MicrobeTrace#to-run-your-own-server) has the current instructions. In short:

- **Docker:** `docker build -t microbetrace . && docker run -p 5000:5000 microbetrace`, then open http://localhost:5000/ .
- **Any static host:** `npm ci && npm run bundle && npm run cache && npm run site`, then publish the `_site/` directory. This needs the Node.js version named in `package.json`.

The README is kept up to date with the code, so trust it over this page if they ever disagree.

To work on MicrobeTrace itself, see [CONTRIBUTING.md](https://github.com/aaboyles/MicrobeTrace/blob/master/CONTRIBUTING.md) and the README's Development section.
