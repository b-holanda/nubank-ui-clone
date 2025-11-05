# Nubank UI Clone

A simple Expo + React Native application that recreates parts of Nubank's mobile interface. The project demonstrates a themed layout, reusable UI components, and a navigation flow built with React Navigation.

## Features

- **Expo powered** development workflow with TypeScript support for rapid iteration. 
- **Stack navigation** with an initial Home screen and a placeholder secondary screen wired through a Route helper. 
- **Container/View pattern** that separates presentation from logic across screens and components. 
- **Themed styling** using Styled Components to provide reusable layout wrappers and consistent branding. 
- **Shared UI building blocks** such as the Nubank header and placeholder tabs module ready for future expansion. 

## Project Structure

```text
nubank-ui-clone/
├── App.tsx                 # Application entry point, sets up the status bar and navigator
├── app.json                # Expo configuration
├── assets/                 # App icons, splash screen, and Nubank logo assets
├── components/             # Reusable UI components following Container/View pattern
│   ├── Header/
│   └── Tabs/
├── navigation/             # React Navigation configuration
├── screens/                # Screen modules composed of container + view + styles
│   ├── Home/
│   └── Screen2/
├── theme/                  # Shared styled-component wrappers for layout and branding
├── utils/Router.ts         # Simple helper to declare navigation routes
├── package.json            # Dependencies and npm scripts
└── tsconfig.json           # TypeScript configuration
```

## Getting Started

### Prerequisites

- Node.js 14 or newer
- npm or yarn package manager
- Expo CLI (`npm install -g expo-cli`) for running on simulators or physical devices

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the Expo development server:
   ```bash
   npm run start
   ```
3. Follow the on-screen prompts to open the project in the Expo Go app, an Android emulator, an iOS simulator, or the web browser.

### Available Scripts

| Script | Description |
| ------ | ----------- |
| `npm run start` | Launches the Metro bundler with Expo. |
| `npm run android` | Starts the project targeting an Android device/emulator. |
| `npm run ios` | Starts the project targeting the iOS simulator. |
| `npm run web` | Runs the project in a web browser via Expo for Web. |
| `npm run eject` | Ejects the project from the Expo managed workflow. |

## Architectural Notes

- Each component and screen is split into a **container** (logic and data handling) and a **view** (presentation) to keep responsibilities clear and enable easier testing and maintenance.
- Navigation routes are declared in a single `routes.ts` file and instantiated through a lightweight `Route` class, making it straightforward to add new screens. 
- Shared layout primitives such as `Container` and `NubankContainer` enforce consistent spacing and theming across the app. 

## Contributing

1. Fork the repository and create a feature branch.
2. Make your changes following the container/view structure already in use.
3. Run `npm run start` (and platform-specific commands if applicable) to validate your changes.
4. Submit a pull request describing the updates.

## License

This project is provided for educational purposes and does not include an explicit license. Please contact the repository owner for usage inquiries.
