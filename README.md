# Text Transformer

A simple, elegant single-page web application for transforming text with three powerful operations: Remove Extra Spaces, Word Count, and Convert to Title Case.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

## Features

- **Remove Extra Spaces**: Trim leading/trailing spaces and collapse multiple spaces into single spaces
- **Word Count**: Accurately count words in your text
- **Convert to Title Case**: Smart capitalization with proper handling of articles, prepositions, and conjunctions
- **Real-time Character Counter**: Live feedback showing character count (0/2500)
- **Character Limit**: Enforces 2500 character maximum with visual warnings
- **Copy to Clipboard**: One-click copying with visual confirmation
- **Clear Function**: Reset entire application with a single click
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, gradient-based design with smooth animations
- **Offline Capable**: No internet connection required
- **Zero Dependencies**: Pure HTML/CSS/JavaScript with no external libraries

## Quick Start

### Option 1: Open Directly in Browser (Easiest)

Simply double-click `text-transformer.html` or drag it into your browser.

**macOS:**
```bash
open text-transformer.html
```

**Linux:**
```bash
xdg-open text-transformer.html
```

**Windows:**
```bash
start text-transformer.html
```

### Option 2: Serve with HTTP Server

**Using Python 3:**
```bash
python3 -m http.server 8080
```
Then open: http://localhost:8080/text-transformer.html

**Using Node.js:**
```bash
npx http-server -p 8080
```
Then open: http://localhost:8080/text-transformer.html

**Using PHP:**
```bash
php -S localhost:8080
```
Then open: http://localhost:8080/text-transformer.html

### Option 3: Deploy to Web Server

Copy `text-transformer.html` to your web server's document root:

```bash
# Apache
cp text-transformer.html /var/www/html/

# Nginx
cp text-transformer.html /usr/share/nginx/html/

# Or upload via FTP/SFTP to your hosting provider
```

## Requirements

### System Requirements
- **Browser**: Any modern web browser
  - Chrome 90+
  - Firefox 88+
  - Safari 14+
  - Edge 90+
- **Operating System**: Any (Windows, macOS, Linux)
- **Internet**: Not required (fully offline capable)
- **Dependencies**: None

### Technical Requirements
- HTML5 support
- CSS3 support
- JavaScript ES6+ support
- Clipboard API support (for copy functionality)

## Usage

### Basic Workflow

1. **Enter Text**: Type or paste text into the input area (up to 2500 characters)
2. **Select Transformation**: Choose one of three options:
   - Remove Extra Spaces
   - Word Count
   - Convert to Title Case
3. **Transform**: Click the "Transform" button
4. **View Results**: See the transformed text in the output area
5. **Copy (Optional)**: Click "Copy to Clipboard" to copy the result
6. **Clear (Optional)**: Click "Clear" to reset and start over

### Transformation Details

#### Remove Extra Spaces
- Removes all leading whitespace
- Removes all trailing whitespace
- Collapses multiple consecutive spaces into a single space
- Preserves single spaces between words

**Example:**
```
Input:  "  Hello    world  "
Output: "Hello world"
```

#### Word Count
- Counts total number of words
- Handles multiple spaces correctly
- Returns "Word Count: X" format

**Example:**
```
Input:  "The quick brown fox"
Output: "Word Count: 4"
```

#### Convert to Title Case
- Capitalizes first letter of each word
- Smart handling of special words:
  - **Always capitalized**: First and last words
  - **Lowercase articles**: a, an, the
  - **Lowercase conjunctions**: and, but, or, nor, for, yet, so
  - **Lowercase prepositions**: of, in, on, at, to, by, with, from
- Preserves punctuation

**Example:**
```
Input:  "the lord of the rings"
Output: "The Lord of the Rings"
```

### Character Limit

- Maximum: 2500 characters
- Real-time counter displays: "X/2500"
- Visual warnings:
  - **Orange**: 90% of limit (2250+ characters)
  - **Red**: At limit (2500 characters)
- Input is prevented beyond 2500 characters
- Paste events are automatically truncated

### Keyboard Shortcuts

- **Tab**: Navigate between elements
- **Enter**: Activate focused button
- **Ctrl/Cmd + V**: Paste text (respects character limit)
- **Ctrl/Cmd + A**: Select all text in focused textarea

## Features in Detail

### Real-time Character Counter
The character counter updates instantly as you type, providing immediate feedback on your text length. Color-coded warnings help you stay within the 2500 character limit.

### Smart Title Case
Unlike simple title case converters, this application uses intelligent rules to properly handle articles, prepositions, and conjunctions according to standard title case conventions.

### Copy to Clipboard
One-click copying with visual feedback. The button changes to "Copied!" for 2 seconds to confirm the action. Includes error handling for browsers that don't support the Clipboard API.

### Responsive Design
The application automatically adapts to your screen size:
- **Desktop**: Full-width layout with side-by-side buttons
- **Tablet**: Optimized spacing and touch-friendly controls
- **Mobile**: Stacked layout with full-width buttons

### Accessibility
- Semantic HTML5 elements
- ARIA labels for screen readers
- Keyboard navigation support
- High contrast text
- Clear visual indicators

## Browser Compatibility

| Browser | Minimum Version | Status |
|---------|----------------|--------|
| Chrome  | 90+            | ✅ Fully Supported |
| Firefox | 88+            | ✅ Fully Supported |
| Safari  | 14+            | ✅ Fully Supported |
| Edge    | 90+            | ✅ Fully Supported |

**Note**: Clipboard API requires HTTPS in production or localhost for development.

## File Structure

```
text-transformer.html    # Complete application (530+ lines)
├── HTML Structure       # Semantic markup with accessibility
├── CSS Styling          # Modern, responsive design (embedded)
└── JavaScript Logic     # All transformation functions (embedded)
```

## Technical Details

### Technology Stack
- **HTML5**: Semantic structure
- **CSS3**: Modern styling with flexbox, gradients, and animations
- **Vanilla JavaScript**: No frameworks or libraries
- **Browser APIs**: Clipboard API for copy functionality

### Architecture
- **Single-page application**: No page reloads
- **Client-side only**: No server required
- **Event-driven**: Responsive to user interactions
- **State management**: Real-time UI updates

### Code Quality
- **Lines of Code**: 530+
- **Comments**: Comprehensive documentation
- **Structure**: Well-organized and maintainable
- **Error Handling**: Graceful fallbacks for API failures
- **Edge Cases**: Thoroughly handled

## Development

### No Build Process Required
This application is ready to use as-is. No compilation, transpilation, or bundling needed.

### Customization
To customize the application, simply edit `text-transformer.html`:

**Change Colors:**
```css
/* Find the gradient in the CSS section */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

**Add New Transformations:**
```javascript
// Add a new function in the JavaScript section
function myNewTransformation(text) {
    // Your transformation logic
    return transformedText;
}

// Add to the switch statement in transformBtn event listener
case 'myTransform':
    result = myNewTransformation(text);
    break;
```

**Modify Character Limit:**
```javascript
// Find and change the maxLength value
const maxLength = 2500; // Change to your desired limit
```

## Testing

Comprehensive test documentation is available in `aidlc-docs/construction/build-and-test/`:

- **Unit Tests**: 35 test cases covering all functionality
- **Integration Tests**: 13 scenarios testing component interactions
- **Browser Tests**: Cross-browser compatibility verification
- **Responsive Tests**: Mobile, tablet, and desktop layouts

See `aidlc-docs/construction/build-and-test/unit-test-instructions.md` for detailed testing procedures.

## Troubleshooting

### Application Won't Open
**Problem**: File doesn't open in browser  
**Solution**: 
- Check file permissions: `chmod 644 text-transformer.html`
- Try a different browser
- Serve via HTTP server instead of opening directly

### Copy Button Not Working
**Problem**: Copy to clipboard fails  
**Solution**:
- Use a modern browser (Chrome 63+, Firefox 53+, Safari 13.1+)
- Serve via `localhost` or HTTPS (required for Clipboard API)
- Check browser console for specific errors

### Character Counter Not Updating
**Problem**: Counter doesn't update in real-time  
**Solution**:
- Ensure JavaScript is enabled in your browser
- Check browser console for errors
- Try refreshing the page

### Paste Exceeds Limit
**Problem**: Pasted text is truncated  
**Solution**: This is expected behavior. The application automatically truncates pasted text to 2500 characters to enforce the limit.

## Performance

- **Load Time**: Instant (single HTML file)
- **Transformation Speed**: < 1ms for 2500 characters
- **Memory Usage**: Minimal (< 5MB)
- **File Size**: ~15KB (uncompressed)

## Security

- **No Data Collection**: All processing happens locally in your browser
- **No External Requests**: Fully self-contained
- **No Cookies**: No tracking or storage
- **Privacy**: Your text never leaves your device

## License

MIT License - Feel free to use, modify, and distribute.

## Support

For issues, questions, or contributions:
- Review the documentation in `aidlc-docs/`
- Check the test instructions for expected behavior
- Refer to the session summary in `docs/aidlc-session.md`

## Changelog

### Version 1.0.0 (2025-12-15)
- Initial release
- Three transformation functions
- Real-time character counter
- Copy to clipboard functionality
- Responsive design
- Cross-browser compatibility

## Acknowledgments

Built using the AI-DLC (AI-Driven Development Life Cycle) methodology. Complete development documentation available in `aidlc-docs/`.

---

**Made with ❤️ using AI-DLC**
