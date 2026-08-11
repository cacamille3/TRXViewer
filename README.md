# TRX Viewer

A modern, feature-rich web-based viewer for Visual Studio Test Results (.trx files). View your test results in a clean, user-friendly interface with support for dark mode, locale formatting, and GitHub Pages deployment.

## Features

### Visual Test Results Display
- **Summary Dashboard** - Total tests, passed/failed counts, and duration at a glance
- **Color-Coded Status** - Instantly see test outcomes with vibrant status badges
- **Detailed Test Information** - Expandable cards showing:
  - Test descriptions and categories
  - Console output (StdOut)
  - Error messages and stack traces
  - Execution times and computer names

### User Experience
- **Drag & Drop** - Simply drag .trx files onto the page
- **File Chooser** - Browse for files with a click
- **Dark Mode** - Toggle between light and dark themes (preference saved)
- **Responsive Design** - Works on desktop, tablet, and mobile

### Internationalization
- **Locale-Aware Dates** - Automatically formats dates/times according to your system locale
- **Locale-Aware Numbers** - Number formatting respects regional settings

### GitHub Pages Support
- **URL Parameters** - Load files directly via URL
- **Remote File Loading** - Fetch .trx files from your repository
- **Shareable Links** - Share test results with a simple URL

## Usage

### Local Usage

1. Open `index.html` or `trx-viewer.html` in your web browser
2. Choose a .trx file using one of these methods:
   - Click "Choose .trx file" button
   - Drag and drop a .trx file onto the drop zone
   - Use URL parameters (see below)

### GitHub Pages Deployment

#### Setup GitHub Pages

1. Push this repository to GitHub
2. Go to your repository settings
3. Navigate to "Pages" section
4. Under "Source", select your branch (usually `main`)
5. Click "Save"
6. Your site will be available at: `https://yourusername.github.io/TRXViewer/`

#### Loading Files via URL

Once deployed, you can load .trx files in several ways:

**Method 1: URL Parameter**
```
https://yourusername.github.io/TRXViewer/?file=DevMgr_TestLoytecFirmwareList.trx
```

**Method 2: Hash Parameter**
```
https://yourusername.github.io/TRXViewer/#DevMgr_TestLoytecFirmwareList.trx
```

**Method 3: Relative Paths**
```
https://yourusername.github.io/TRXViewer/?file=results/test-results.trx
```

**Method 4: Full URLs**
```
https://yourusername.github.io/TRXViewer/?file=https://example.com/path/to/results.trx
```

### Examples

With the included sample file:
```
https://yourusername.github.io/TRXViewer/?file=DevMgr_TestLoytecFirmwareList.trx
```

## File Structure

```
TRXViewer/
├── index.html                           # Main viewer (GitHub Pages default)
├── trx-viewer.html                      # Same as index.html
├── DevMgr_TestLoytecFirmwareList.trx   # Sample TRX file
└── README.md                            # This file
```

## TRX File Format

This viewer supports the Visual Studio Test Results (.trx) XML format, which includes:
- Test run metadata (name, ID, timestamps)
- Test definitions (categories, descriptions, properties)
- Test results (outcomes, durations, output)
- Error information (messages, stack traces)
- Summary statistics

## Browser Compatibility

Works in all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

Requires JavaScript enabled.

## Theme Toggle

- Click the theme button in the top-right corner
- Toggle between Light (☀️) and Dark (🌙) modes
- Your preference is saved in localStorage

## Keyboard Shortcuts

- Click on any test result card to expand/collapse details
- Use browser's built-in zoom for better readability

## Tips

1. **Share Results**: Deploy to GitHub Pages and share the URL with teammates
2. **Bookmark**: Save frequently used result files with URL parameters
3. **CI/CD Integration**: Link directly to test results from your CI/CD pipeline
4. **Dark Mode**: Use dark mode for reduced eye strain during long sessions
5. **Mobile Viewing**: View test results on your phone or tablet

## Privacy

- All processing happens in your browser
- No data is sent to external servers
- Files are loaded locally or from URLs you specify
- Theme preferences stored in browser localStorage only

## License

Free to use and modify for your needs.

## Contributing

Feel free to submit issues or pull requests to improve the viewer!

## Examples URLs (After GitHub Pages Setup)

Replace `yourusername` with your GitHub username:

- Homepage: `https://yourusername.github.io/TRXViewer/`
- Sample File: `https://yourusername.github.io/TRXViewer/?file=DevMgr_TestLoytecFirmwareList.trx`
- Dark Mode: Add `&theme=dark` or toggle after loading

Enjoy viewing your test results! 🎉
