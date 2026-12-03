# Investment Tracking App UI

A web-based investment tracking application built with React and TypeScript. The application provides an interface for managing investment portfolios and monitoring financial assets through a centralized dashboard.

It communicates with the Investment Tracking App REST API to retrieve and manage user-specific investment data.

## Features

- **User Authentication:** JWT-based authentication for secure access to the application.
- **Portfolio Management:** View and manage personal investment portfolios.
- **Investment Tracking:** Monitor different financial asset types, including BIST 100 stocks, foreign currencies, precious metals, and debts.
- **Market Data:** Display financial instrument data retrieved through the backend API.
- **User-Specific Data:** Access investment records associated with the authenticated user.
- **API Integration:** Communicate with backend REST endpoints using Axios.
- **Navigation:** Client-side routing with React Router.
- **State Management:** Manage application state using Zustand.
- **Responsive UI Components:** Build consistent user interfaces using Ant Design.

## Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | UI development |
| TypeScript | Static typing |
| Ant Design 6 | UI component library |
| Axios | HTTP client and API communication |
| React Router DOM | Client-side routing |
| Zustand | State management |
| JWT Decode | JWT payload decoding |
| Create React App | Development and build tooling |

## Application Architecture

The application is developed using React and TypeScript, with a component-based architecture.

The main architectural responsibilities include:

- **Components:** Reusable UI elements and application views.
- **API Communication:** HTTP requests and communication with backend REST endpoints through Axios.
- **State Management:** Centralized client-side state management using Zustand.
- **Routing:** Navigation between application pages using React Router.
- **Authentication:** JWT-based authentication and token handling.

## Backend Integration

This application communicates with a separate Spring Boot REST API.

**Backend Repository:** [Investment Tracking App](https://github.com/OgulcanOnder/investment-tracking-app)

The frontend uses Axios to communicate with the backend API.

Default API base URL:

```text
http://localhost:8080/api
```

Make sure the backend application is running before using the frontend.

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- Running instance of the Investment Tracking App backend

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/OgulcanOnder/investment-tracking-app-ui.git
```

**2. Navigate to the project directory**

```bash
cd investment-tracking-app-ui
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm start
```

The application will be available at:

```text
http://localhost:3000
```

### Available Scripts

| Command | Description |
|---|---|
| `npm start` | Starts the development server |
| `npm test` | Runs the test suite |
| `npm run build` | Creates an optimized production build |
| `npm run eject` | Ejects Create React App configuration |

## Project Status

The project is under active development. New features, UI improvements, and application enhancements are being implemented.

## Author

**Oğulcan Önder**

- GitHub: [@OgulcanOnder](https://github.com/OgulcanOnder)
