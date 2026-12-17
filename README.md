# GlobaLeaks - Custom Build

 
This repository contains a customized version of GlobaLeaks with visual/UI modifications.
 
## Quick Links
- See full Repository [here](https://github.com/taneron/GlobaLeaks/tree/pilger) 
- **[Full Customization Guide](CUSTOMIZATION_GUIDE.md)** - Comprehensive documentation for modifying GlobaLeaks builds
- [GlobaLeaks Official Documentation](https://docs.globaleaks.org/)

## Quick Start: UI Update Flow

The custom client must be built from the same GlobaLeaks version that runs on
the server (`dpkg -l globaleaks`). This branch is based on **v5.0.101**.

### Build

```bash
cd client
CYPRESS_INSTALL_BINARY=0 npm ci
npx grunt build
tar -C build -czf ../globaleaks-client-pilger.tar.gz .
```

### Deploy on the production server

Deploy the whole client folder, not only `js/`: the custom stylesheet is
compiled into `css/styles.css` and `index.html` carries the noindex tag.

```bash
scp globaleaks-client-pilger.tar.gz admin@production-server:~/
ssh admin@production-server
sudo mv /usr/share/globaleaks/client /usr/share/globaleaks/client-stock-$(date +%Y%m%d)
sudo mkdir /usr/share/globaleaks/client
sudo tar -C /usr/share/globaleaks/client -xzf ~/globaleaks-client-pilger.tar.gz
sudo chown -R root:root /usr/share/globaleaks/client
sudo chmod -R u=rwX,go=rX /usr/share/globaleaks/client
```

### Upgrading GlobaLeaks

`apt upgrade` of the `globaleaks` package overwrites the client with the stock
one, so the package is kept on hold (`sudo apt-mark hold globaleaks`). To
upgrade: merge the new upstream tag into `pilger` (via PR), build, then
`apt-mark unhold globaleaks && apt install globaleaks && apt-mark hold globaleaks`
and deploy the new client right away.

---

## Customizations in This Version
 
### Custom Pages Added
- `/datenschutz` - Privacy policy page
- `/impressum` - Legal notice page
 
### UI Modifications
- Simplified footer
- Custom styling via `additional.styles.css`
- Hidden elements for white-labeling
 
### Files Modified
- `client/app/src/app.routes.ts` - Added custom routes
- `client/app/src/shared/partials/footer/footer.component.html` - Simplified footer
- `client/app/tenant-css/` - Reference copies (2026-12-08) of the CSS uploaded per tenant in the admin UI. The live files are stored in the GlobaLeaks data directory and migrate with it; `additional.styles*.css` are older drafts of them
- `client/app/css/hinweisgeberschutz.css` - Global CSS overrides, bundled into `styles.css` via `client/angular.json`
- `client/app/index.html` - noindex/nofollow meta tag
- `client/app/src/pages/pilgermair/` - Custom page components
 
---
 
## Development
 
```bash
cd client
npm install
ng serve --proxy-config proxy.conf.json
```
 
Access at `http://localhost:4200`
 
---
 
## Production Build
 
```bash
cd client
npm install
grunt build
```
 
Output in `client/build/`
 
---
 
For detailed instructions, see the **[Customization Guide](CUSTOMIZATION_GUIDE.md)**.
