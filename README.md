# Docebo Import Tool - Browser Extension

## CORS Bypass Solution

This browser extension version bypasses the CORS (Cross-Origin Resource Sharing) restrictions that prevent the web version from working with Docebo APIs.

## Installation Instructions

### 1. Download Extension Files
Download these three files to a folder on your computer:
- `manifest.json`
- `popup.html` 
- `importertool.html`

### 2. Enable Developer Mode in Chrome
1. Open Chrome browser
2. Go to `chrome://extensions/`
3. Toggle **"Developer mode"** ON (top right corner)

### 3. Load the Extension
1. Click **"Load unpacked"** button
2. Select the folder containing the extension files
3. The extension should appear in your extensions list

### 4. Use the Extension
1. Click the extension icon in your browser toolbar
2. Click **"Open Import Tool"** 
3. The tool will open in a new tab with CORS bypass enabled

## Why This Works

- **Browser Extensions** have special permissions that bypass CORS restrictions
- **Host Permissions** in `manifest.json` allow direct API access to `*.docebosaas.com`
- **No Server Required** - runs entirely in your browser with enhanced permissions

## Alternative Solutions

If you prefer not to use a browser extension:

### Option 1: Postman/API Client
- Use Postman or similar API client tools
- Import the generated CSV data manually
- Make API calls directly without browser restrictions

### Option 2: Desktop Application
- Consider using a desktop application version
- Desktop apps don't have browser CORS restrictions
- Contact your IT department for enterprise solutions

### Option 3: Server-Side Proxy
- Set up a server-side proxy to handle API calls
- Proxy server makes calls to Docebo API
- Your browser connects to the proxy (same-origin)

## Security Notes

- Extension only requests permissions for Docebo domains
- No data is sent to external servers
- All processing happens locally in your browser
- Review the `manifest.json` file to see exact permissions

## Support

For questions or issues:
- Check the browser console for error messages
- Verify your Docebo OAuth2 app configuration
- Ensure your Docebo credentials are correct