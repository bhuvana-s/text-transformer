# Build Instructions - Text Transformer

## Prerequisites
- **Build Tool**: None (static HTML file)
- **Dependencies**: None (vanilla JavaScript)
- **Environment Variables**: None required
- **System Requirements**: 
  - Modern web browser (Chrome, Firefox, Safari, Edge)
  - No server or runtime environment needed

## Build Steps

### 1. Install Dependencies
```bash
# No dependencies to install
# This is a self-contained HTML file with no external dependencies
```

**Note**: The application is a single HTML file with embedded CSS and JavaScript. No build process or package manager is required.

### 2. Configure Environment
```bash
# No environment configuration needed
# Application runs entirely in the browser
```

### 3. Build All Units
```bash
# No build step required
# The text-transformer.html file is ready to use as-is
```

**Deployment**: Simply copy `text-transformer.html` to any web server or open directly in a browser.

### 4. Verify Build Success
- **Expected Output**: N/A (no build process)
- **Build Artifacts**: `text-transformer.html` (single file, ~530 lines)
- **Common Warnings**: None

## Deployment Options

### Option 1: Open Directly in Browser
```bash
# macOS
open text-transformer.html

# Linux
xdg-open text-transformer.html

# Windows
start text-transformer.html
```

### Option 2: Serve with Simple HTTP Server
```bash
# Python 3
python3 -m http.server 8000

# Node.js (if http-server is installed)
npx http-server -p 8000

# Then open: http://localhost:8000/text-transformer.html
```

### Option 3: Deploy to Web Server
```bash
# Copy to web server document root
cp text-transformer.html /var/www/html/

# Or upload via FTP/SFTP to hosting provider
```

## File Structure
```
text-transformer.html    # Complete application (530+ lines)
├── HTML Structure       # Lines 1-250
├── CSS Styling          # Lines 15-200 (embedded in <style>)
└── JavaScript Logic     # Lines 250-530 (embedded in <script>)
```

## Troubleshooting

### File Won't Open in Browser
- **Cause**: File permissions or browser security settings
- **Solution**: 
  1. Check file permissions: `chmod 644 text-transformer.html`
  2. Try a different browser
  3. Serve via HTTP server instead of opening directly

### Clipboard API Not Working
- **Cause**: Browser doesn't support Clipboard API or HTTPS required
- **Solution**: 
  1. Use a modern browser (Chrome 63+, Firefox 53+, Safari 13.1+)
  2. If testing locally, use `localhost` or serve via HTTPS
  3. Fallback error message will be displayed to user

## Validation

### HTML Validation
```bash
# Validate HTML structure (if validator installed)
# Or use online validator: https://validator.w3.org/
```

### Browser Compatibility Check
Test in multiple browsers:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

## Success Criteria
- [x] File opens in browser without errors
- [x] No console errors or warnings
- [x] All UI elements render correctly
- [x] Responsive design works on different screen sizes
- [x] All functionality is accessible
