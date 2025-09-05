# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a Vue.js 3 trading application that displays market data for stock symbols. The app is built with modern Vue 3 Composition API patterns, uses Vite for build tooling, and follows a component-based architecture.

**Key Technologies:**
- Vue 3 with Options API
- Vue Router 4 for routing
- Pinia for state management (configured but not actively used)
- Vite for build tooling and development server
- Axios for HTTP requests (installed but not actively used)

## Development Commands

### Core Development Workflow
```bash
# Install dependencies
npm install

# Start development server (runs on http://localhost:3000)
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview
```

### Code Quality
```bash
# Lint code with ESLint
npm run lint

# Format code with Prettier
npm run format
```

### Testing
Currently, no testing framework is configured. Tests would need to be added to the project.

## Architecture Overview

### Application Structure
The app follows a standard Vue.js single-page application structure:

- **App.vue**: Root component containing the Header and router-view
- **Router**: Simple routing with a single Dashboard route
- **Components**: Reusable UI components (Header, SymbolCard)
- **Views**: Page-level components (Dashboard)

### Data Flow and State Management
- **Mock Data**: Currently uses hardcoded stock symbols in `Dashboard.vue`
- **Local Component State**: Uses Vue's reactive data properties
- **Auto-refresh**: Data refreshes every 30 seconds with simulated API calls
- **Search**: Client-side filtering of symbols by ticker or company name

### Key Components

**Dashboard.vue** - Main view component that:
- Manages the list of stock symbols
- Handles search functionality with computed properties
- Implements auto-refresh with `setInterval`
- Contains mock API simulation logic
- Uses CSS Grid for responsive symbol card layout

**SymbolCard.vue** - Displays individual stock data:
- Takes stock data as props (symbol, price, change, volume, etc.)
- Formats large numbers (volume, market cap) with helper methods
- Uses dynamic CSS classes for positive/negative price changes
- Implements hover effects and color-coded borders

**Header.vue** - Navigation component:
- Simple branding and navigation structure
- Ready for additional navigation items

### Styling Architecture
- **Scoped CSS**: Each component uses scoped styles
- **Global Styles**: Basic reset and typography in `src/style.css`
- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox
- **Color Scheme**: Professional trading theme (dark header, green/red for gains/losses)

## API Integration Notes

The application currently uses mock data but is structured for easy API integration:

1. **Replace Mock Logic**: The `refreshData()` method in Dashboard.vue simulates API calls
2. **Axios Ready**: HTTP client is installed and can be imported
3. **Error Handling**: Basic loading states are implemented
4. **Data Structure**: Symbol objects follow a consistent schema

To connect real API:
- Replace the mock data array in Dashboard.vue
- Implement actual API calls in the `refreshData()` method
- Consider moving API logic to a separate service layer or Pinia store

## Development Patterns

### Vue Patterns Used
- **Options API**: All components use the Options API syntax
- **Scoped Slots**: Not currently used but structure supports them
- **Computed Properties**: Used for search filtering
- **Lifecycle Hooks**: `mounted` and `beforeUnmount` for auto-refresh logic

### File Organization
```
src/
├── components/     # Reusable UI components
├── views/         # Page-level components
├── router/        # Vue Router configuration
├── App.vue        # Root component
├── main.js        # Application entry point
└── style.css      # Global styles
```

## Important Development Considerations

### State Management
- Pinia is installed but not actively used
- Current state is managed at component level
- Consider moving to Pinia stores when adding features like user authentication or portfolio tracking

### Performance
- Auto-refresh is implemented but could be optimized with WebSocket connections for real-time data
- Large symbol lists may need virtualization for performance

### Future Extensibility
The codebase is structured to easily add:
- Real API integration
- User authentication
- Portfolio tracking
- Additional trading features
- Charts and technical indicators
