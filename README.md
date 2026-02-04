# LogLens Pro 🔍

Professional log analysis Chrome extension for developers and DevOps. Parse, filter, search, and visualize logs directly in your browser.

## Why LogLens Pro?

Log analysis shouldn't require:
- Switching to terminal
- Copy-pasting logs
- Installing separate tools
- Learning complex syntax

LogLens Pro brings powerful log analysis to where you already work.

## Features

### 🚀 Core Features
- **Multi-format parsing** - JSON, plain text, syslog, Apache, Nginx
- **Smart filtering** - Regex, keyword, time range, log level
- **Live tailing** - Watch logs update in real-time
- **Visualizations** - Timeline, frequency charts, error distribution
- **Export options** - CSV, JSON, filtered subsets

### 🎯 Advanced Tools
- **Pattern detection** - Auto-identify common log patterns
- **Anomaly detection** - Highlight unusual log entries
- **Correlation** - Link related log entries across sources
- **Bookmarks** - Save important log entries for later
- **Teams** - Share log views with team members

### 💼 Professional Features
- **Custom parsers** - Define your own log formats
- **Saved searches** - Reuse complex filter combinations
- **Alert rules** - Get notified about specific patterns
- **API access** - Integrate with your monitoring stack
- **Dark/light themes** - Comfortable viewing in any environment

## Installation

### Chrome Web Store
1. Visit [Chrome Web Store - LogLens Pro](https://chrome.google.com/webstore/detail/loglens-pro)
2. Click "Add to Chrome"
3. Grant permissions when prompted

### Manual Installation (Developer)
```bash
git clone https://github.com/peerless-scarred/loglens-pro.git
cd loglens-pro
```

1. Open Chrome → `chrome://extensions/`
2. Enable "Developer mode"
3. Click "Load unpacked"
4. Select the `loglens-pro` directory

## Quick Start

1. **Open LogLens Pro** - Click the extension icon
2. **Paste logs** - Copy logs from anywhere (terminal, files, web pages)
3. **Auto-parse** - LogLens detects format and structure
4. **Filter** - Use the sidebar to filter by level, time, or keywords
5. **Analyze** - View visualizations and patterns
6. **Export** - Save filtered results or share with team

## Use Cases

### Development
- Debug application errors
- Monitor local development logs
- Share log snippets with team

### DevOps
- Analyze production logs
- Troubleshoot deployment issues
- Create log dashboards

### Support
- Parse customer log files
- Identify common issues
- Generate support reports

## Pricing

### Free Tier
- Basic log parsing
- Simple filtering
- Local storage only
- Community support

### Pro ($79 one-time)
- Advanced parsing (custom formats)
- Unlimited saved searches
- Team sharing features
- Priority support
- Alert rules
- API access
- Export all formats

## Architecture

```
loglens-pro/
├── manifest.json          # Extension manifest (V3)
├── popup.html            # Main popup UI
├── src/
│   ├── parser.js         # Multi-format log parsing
│   ├── filter.js         # Advanced filtering engine
│   ├── visualizer.js     # Charts and visualizations
│   ├── storage.js        # Local storage and sync
│   └── api.js           # External API integration
├── css/
│   ├── popup.css         # Main styles
│   └── themes.css        # Dark/light themes
└── icons/                # Extension icons
```

## Privacy & Security

- **No data leaves your browser** unless you explicitly export
- **Local processing** - All parsing happens in your browser
- **Optional sync** - Choose to sync settings across devices
- **No tracking** - We don't collect usage data

## Development

```bash
# Install dependencies
npm install

# Build for production
npm run build

# Package for Chrome Web Store
npm run package

# Run tests
npm test
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## Support

- **Documentation**: [docs.loglens.pro](https://docs.loglens.pro)
- **Issues**: [GitHub Issues](https://github.com/peerless-scarred/loglens-pro/issues)
- **Email**: support@blitztools.dev
- **Twitter**: [@loglens_pro](https://twitter.com/loglens_pro)

## License

Copyright © 2026 BlitzTools. All rights reserved.

This is a commercial product. See LICENSE file for details.

---

**LogLens Pro** is part of the BlitzTools family - "Fast tools. Zero bullshit."