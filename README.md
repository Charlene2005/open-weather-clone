# OpenWeather Clone - Vue.js & Tailwind CSS

A complete Vue.js 3 weather application clone inspired by OpenWeather, built exclusively with Vue.js and Tailwind CSS.

## Features

- Hero section with winter-themed background
- Weather search functionality
- Current weather display for London
- Hourly and 8-day forecast sections
- Professional API collections showcase
- Weather data visualization
- Team section with developer and UI designer profiles
- Weather assistant button
- Fully responsive design
- Pure Tailwind CSS styling (no PostCSS plugins)

## Tech Stack

- **Vue.js 3** - Progressive JavaScript framework
- **Tailwind CSS** - Utility-first CSS framework
- **Vite** - Fast build tool and dev server

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open your browser and visit: `http://localhost:3000`

### Build for Production

```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## Project Structure

```
├── src/
│   ├── components/
│   │   ├── WeatherNav.vue         # Navigation bar with team link
│   │   ├── HeroSection.vue        # Hero section with search
│   │   ├── WeatherDisplay.vue     # Current weather display
│   │   ├── ForecastSection.vue    # Hourly and 8-day forecasts
│   │   ├── ProfessionalCollections.vue  # API features showcase
│   │   ├── WeatherDataInfo.vue    # Weather data visualization
│   │   ├── TeamSection.vue        # Team members section
│   │   └── WeatherAssistant.vue   # Assistant floating button
│   ├── App.vue                    # Root component
│   ├── main.js                    # Application entry point
│   └── style.css                  # Global styles with Tailwind
├── index.html                     # HTML entry point
├── vite.config.js                 # Vite configuration
├── tailwind.config.js             # Tailwind configuration
└── package.json                   # Project dependencies

```

## Team Section

The team section displays two team members:

- **Alex Thompson** - Lead Developer
- **Sarah Martinez** - UI/UX Designer

Each member includes their role, bio, and social media links.

## Design System

The project uses a custom color palette with coral/orange accent colors:

- Primary Orange: `#E87448`
- Dark Orange: `#D66239`
- Dark backgrounds for navigation and footer
- Clean, modern typography
- Responsive layouts using Tailwind CSS flexbox and grid

## License

This is a demo project for educational purposes.
