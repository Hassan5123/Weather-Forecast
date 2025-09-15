# Weather Forecast Application

A web-based weather forecasting application that provides current weather data and forecasts for locations worldwide.

## Overview

This application is built using Spring Boot and provides users with accurate weather information including:
- Current weather conditions
- Daily forecasts
- Extended forecasts up to 7 days

## Technologies Used

- Java 17
- Spring Boot
- Maven for dependency management
- REST API for weather data retrieval
- Responsive frontend using HTML, CSS, and JavaScript
- Database for user preferences and history (optional)

## Getting Started

### Prerequisites

- JDK 17 or higher
- Maven 3.6+ installed
- An IDE such as IntelliJ IDEA or Eclipse (optional)

### Installation

1. Clone the repository:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Build the application:
   ```
   ./mvnw clean install
   ```

3. Run the application:
   ```
   ./mvnw spring-boot:run
   ```

4. Access the application in your browser at `http://localhost:8080`

## Configuration

The application can be configured via the `application.properties` file located in `src/main/resources`.

### Weather API Key

To use external weather APIs, you'll need to obtain an API key from a weather service provider such as OpenWeatherMap, WeatherAPI, or AccuWeather. Once obtained, add your API key to the application configuration.

## Features

- **Location Search**: Search for weather by city name, ZIP code, or geolocation
- **Current Conditions**: View current temperature, humidity, wind speed, and more
- **Forecasts**: Access hourly, daily, and weekly weather forecasts
- **Weather Maps**: Visualize weather patterns on interactive maps
- **Responsive Design**: Access weather information on any device

## Contributing

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add some amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request