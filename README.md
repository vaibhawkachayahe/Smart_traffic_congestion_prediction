# Smart Traffic Congestion Detection & Prediction

A single-page interactive dashboard for visualizing traffic congestion and predicting traffic levels for Indian cities.

## Overview

This project is implemented as a standalone `app.html` file. It uses HTML, CSS, and JavaScript to simulate:

- Real-time traffic congestion visualization on a city map
- Live traffic metrics and trend charts
- Route optimization suggestions
- ML-powered congestion prediction controls
- Dataset preview and export UI
- Model performance dashboard with confusion matrix and feature importance

## Features

- Live map simulation with traffic levels: Low, Moderate, High, Severe
- City pins for Hyderabad, Mumbai, Delhi, Bengaluru
- Sidebar panels for overview, routes, and alerts
- Predictive model panel with configurable traffic inputs
- Dataset builder panel with sample statistics and sample table
- Chart.js visualizations for congestion, zone distribution, model comparison, and more

## Usage

1. Open `app.html` in a web browser.
2. Use the top navigation to switch between:
   - `Live Map` for real-time traffic visualization
   - `Predict` to run congestion predictions
   - `Dataset` to inspect sample traffic data
   - `ML Model` to review model performance
3. Interact with the sidebar and map pins for detailed traffic information.

## Dependencies

- `Chart.js` via CDN: `https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js`

## Notes

- This is a frontend prototype only; no backend server is required.
- The traffic data and machine learning predictions are simulated in JavaScript.
- For local use, simply double-click `app.html` or open it in your browser.
