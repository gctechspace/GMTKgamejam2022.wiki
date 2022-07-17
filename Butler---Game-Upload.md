# Build Game
- Settings
  - TBA
    - Compression: gzip
    - Cache: true
    - Several others when we work it out
- Upload to GCTechSpace Google Drive
  - ~/GameJame2022-<version>.zip

# Butler Setup <i>Easy way to upload just the changes</i>
* [Install Butler](https://itch.io/docs/butler/installing.html) for your OS
* [Login/Authorise](https://itch.io/docs/butler/login.html)

* get latest zip file GCTechSpace Google Drive
* butler push --userversion=0.2 --fix-permissions TowerOfDies-0.2.zip gctechspace/tower-of-dies:html-universal
* butler status gctechspace/tower-of-dies:html-universal

