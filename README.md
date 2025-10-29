# Temperature Converter

A simple Node.js temperature converter library with support for Celsius, Fahrenheit, and Kelvin conversions.

## Features

- Convert between Celsius and Fahrenheit
- Convert between Celsius and Kelvin
- Unit tests with Jest

## Installation

```bash
npm install
```

## Usage

```javascript
const converter = require('./src/converter');

// Convert Celsius to Fahrenheit
const fahrenheit = converter.celsiusToFahrenheit(0); // Returns 32

// Convert Fahrenheit to Celsius
const celsius = converter.fahrenheitToCelsius(32); // Returns 0

// Convert Celsius to Kelvin
const kelvin = converter.celsiusToKelvin(0); // Returns 273.15

// Convert Kelvin to Celsius
const celsius = converter.kelvinToCelsius(273.15); // Returns 0
```

## Testing

```bash
npm test
```

## CI/CD

This project includes a Jenkins pipeline configuration for automated testing and deployment.

