# Chart.js Integration Assignment

This project demonstrates how to integrate a non-React JavaScript library (Chart.js) inside a React application. The chart is rendered using a `<canvas>` element accessed through `useRef`, and the Chart.js instance is created and cleaned up inside a `useEffect` hook.

## Features
- React + Vite project
- Vanilla Chart.js (no React wrapper)
- Bar chart example with labels, colors, and title
- Proper cleanup to prevent re-render issues

## How to Run
1. Install dependencies:

npm install

2. Start the development server:
npm run dev


## Reflection
Integrating Chart.js into React helped me understand how to work with non-React libraries inside a React component. Using `useRef` allowed me to access the canvas element directly, and `useEffect` ensured the chart was initialized only once. Adding cleanup logic prevented re-render issues and made the integration stable. This assignment clarified how React interacts with the DOM and how external libraries can be used effectively within React components.
