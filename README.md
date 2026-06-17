# Password Generator

A simple and efficient password generator application built with React and Vite. Generate secure passwords with customizable options for length, numbers, and special characters.

## Features

- **Customizable Length**: Set the password length from 1 to any desired value
- **Optional Numbers**: Toggle to include numeric characters (0-9)
- **Optional Special Characters**: Toggle to include special characters (!@#$%^&*()-+)
- **Copy to Clipboard**: One-click copy functionality to easily save generated passwords
- **Real-time Generation**: Passwords are automatically generated as you adjust settings
- **Clean UI**: Modern, responsive design with Tailwind CSS

## Technologies Used

- **React 19**: Frontend framework
- **Vite**: Build tool and dev server with HMR support
- **Tailwind CSS**: Utility-first CSS framework
- **JavaScript**: Core language

## Installation

1. Clone the repository or navigate to the project directory
2. Install dependencies:
   ```bash
   npm install
   ```

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check code quality

## Getting Started

1. Run the development server:
   ```bash
   npm run dev
   ```
2. Open your browser and navigate to the URL provided (typically `http://localhost:5173`)
3. Adjust the password length using the slider
4. Toggle "Numbers" and "Special Characters" as needed
5. Click the "Copy" button to copy the generated password to your clipboard

## Project Structure

```
src/
├── App.jsx          # Main application component with password generation logic
├── App.css          # Component styles
├── main.jsx         # Application entry point
└── index.css        # Global styles
```

## How It Works

The Password Generator uses React hooks to manage state and generate passwords:
- `useState`: Manages password, length, and character options
- `useCallback`: Optimizes password generation and copy functions
- `useEffect`: Automatically regenerates password when settings change
- `useRef`: Handles clipboard copy functionality
