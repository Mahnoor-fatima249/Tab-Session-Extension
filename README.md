# Tab Session Manager Extension

A browser extension for saving and restoring tab/window sessions. This repository contains the Edge and Firefox versions of the Tab Session Manager extension.

## Repository Structure

```
tab-session-manager/
  - Base/legacy extension version

tab-session-manager-edge/
  - manifest.json
  - background.js
  - dashboard.html
  - dashboard.js
  - popup.html
  - popup.js
  - theme.css
  - theme.js
  - shared.js
  - icons/
    - icon16.png
    - icon32.png
    - icon48.png
    - icon128.png

tab-session-manager-firefox/
  - manifest.json
  - background.js
  - dashboard.html
  - dashboard.js
  - popup.html
  - popup.js
  - theme.css
  - theme.js
  - shared.js
  - icons/
    - icon16.png
    - icon32.png
    - icon48.png
    - icon128.png
  - screenshot.zip

tab-session-manager (1).zip
tab-session-manager (2).zip
tab-session-manager (3).zip
tab-session-manager (4).zip
tab-session-manager (5).zip

tab-session-manager-edge.zip
tab-session-manager-firefox.zip
screenshot.zip (if present)
```

## Extensions Included

### Edge Extension
- `tab-session-manager-edge.zip` - Packaged extension for Microsoft Edge
- Contains all necessary files for session management in Edge browser

### Firefox Extension
- `tab-session-manager-firefox.zip` - Packaged extension for Firefox
- Includes additional `screenshot.zip` for extension preview

### Legacy/Other Versions
- Multiple `.zip` files representing different versions or variations
- `tab-session-manager` directory contains a base/legacy version

## Features

- Save and restore browser tab sessions
- Automatic session saving
- Support for multiple windows
- Dark/Light theme support
- Advanced session management tools

## Installation

1. Clone or download this repository
2. Load the extension into your browser:
   - **Edge**: Navigate to `edge://extensions/` and enable "Developer mode", then load the unpacked extension from `tab-session-manager-edge/`
   - **Firefox**: Navigate to `about:debugging#/this/this_pc` and load the extension from `tab-session-manager-firefox/`

## Development

Each extension version contains:
- `manifest.json` - Extension configuration
- `background.js` - Background script for session saving
- `dashboard.html/js` - User interface for managing sessions
- `popup.html/js` - Browser action popup
- `theme.css/js` - Styling and theming
- `shared.js` - Common utility functions
- `icons/` - Extension icons in various sizes (16, 32, 48, 128 pixels)

## License

This project is open source. See individual extension files for specific licensing information.