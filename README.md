# Trading App - Vue.js

A modern, responsive trading application built with Vue.js that displays the latest symbols and market data for your trading interests.

## Features of this app

- 📊 **Real-time Market Data Display** - View latest stock symbols with current prices, changes, and market data
- 🔍 **Symbol Search** - Search through symbols and company names
- 🔄 **Auto-refresh** - Data automatically refreshes every 30 seconds
- 📱 **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- 🎨 **Modern UI** - Clean, professional interface with intuitive navigation
- ⚡ **Fast Performance** - Built with Vite for lightning-fast development and builds

## Technology Stack

- **Vue.js 3** - Progressive JavaScript framework
- **Vue Router 4** - Official router for Vue.js
- **Pinia** - State management library
- **Vite** - Next generation frontend tooling
- **Axios** - Promise-based HTTP client
- **CSS3** - Modern styling with Flexbox and Grid

## Quick Start

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd trading-app-vue
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to view the application

### Build for Production

```bash
npm run build
```

The production build will be created in the `dist/` directory.

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
trading-app-vue/
├── public/
│   └── vite.svg
├── src/
│   ├── components/
│   │   ├── Header.vue          # Navigation header component
│   │   └── SymbolCard.vue      # Individual symbol card component
│   ├── router/
│   │   └── index.js           # Vue Router configuration
│   ├── views/
│   │   └── Dashboard.vue      # Main dashboard view
│   ├── App.vue               # Root component
│   ├── main.js              # Application entry point
│   └── style.css           # Global styles
├── index.html              # HTML entry point
├── package.json           # Project dependencies and scripts
├── vite.config.js        # Vite configuration
└── README.md            # Project documentation
```

## Components

### SymbolCard
Displays individual stock symbol information including:
- Symbol ticker and company name
- Current price and price changes
- Volume and market capitalization
- Color-coded positive/negative changes

### Header
Navigation component with:
- Application branding
- Navigation links
- Responsive design

### Dashboard
Main view component featuring:
- Grid layout of symbol cards
- Search functionality
- Refresh controls
- Loading states

## Configuration

### Adding New Symbols

To add new symbols to track, modify the `symbols` array in `src/views/Dashboard.vue`:

```javascript
symbols: [
  {
    symbol: 'AAPL',
    companyName: 'Apple Inc.',
    currentPrice: 182.75,
    change: 2.45,
    changePercent: '+1.36',
    volume: 45123000,
    marketCap: 2890000000000
  }
  // Add more symbols here
]
```

### Connecting to Real API

To connect to a real trading API:

1. Replace the mock data refresh logic in `Dashboard.vue`
2. Install and configure your preferred API client
3. Update the `refreshData()` method to fetch from your API endpoint

Example with a hypothetical API:

```javascript
async refreshData() {
  this.loading = true
  try {
    const response = await axios.get('/api/symbols')
    this.symbols = response.data
  } catch (error) {
    console.error('Failed to fetch market data:', error)
  } finally {
    this.loading = false
  }
}
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Lint code with ESLint
- `npm run format` - Format code with Prettier

## Browser Support

This application supports all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Future Enhancements

- [ ] Connect to real-time trading APIs
- [ ] Add portfolio tracking
- [ ] Implement user authentication
- [ ] Add watchlist functionality
- [ ] Include trading charts and technical indicators
- [ ] Add price alerts and notifications
- [ ] Implement dark/light theme toggle
- [ ] Add export functionality for data

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

If you encounter any issues or have questions, please create an issue in the project repository.

---

**Happy Trading!** 📈
