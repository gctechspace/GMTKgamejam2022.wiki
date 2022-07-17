# Build Game
- Settings
  - TBA
    - Compression: gzip
    - Cache: true
    - Several others when we work it out
- Upload to GCTechSpace Google Drive
  - ~/GameJame2022-<version>.zip

# Setting up butler
* [Install Butler](https://itch.io/docs/butler/installing.html) for your OS
* [Login/Authorise](https://itch.io/docs/butler/login.html)

* get latest zip file GCTechSpace Google Drive
* butler push --userversion=0.2 --fix-permissions TowerOfDies-0.2.zip gctechspace/tower-of-dies:html-universal
* butler status gctechspace/tower-of-dies:html-universal

# Butler Setup
* Install Locally
* Login

---
Notes:
* We got the Unable to parse Build/Build.framework.js.br! This can happen if build compression was enabled but web server hosting the content was misconfigured to not serve the file with HTTP Response Header "Content-Encoding: br" present. Check browser Console and Devtools Network tab to debug.
* You need to change the Publising Settings -> Compression to gzip to resolve when publishing the build
* <b>Still trying to resolve this</b>

