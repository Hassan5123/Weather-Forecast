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

4. Access the application in your browser at `http://localhost:3005`

## Configuration

The application can be configured via the `application.properties` file located in `src/main/resources`. By default, the application runs on port 3005.

### Environment Variables (.env)

This application uses environment variables to securely store sensitive information like API keys. To set up:

1. Create a `.env` file in the root directory (if it doesn't already exist)
2. Add your Weatherbit API key in the following format:
   ```
   WEATHERBIT_API_KEY=your_api_key_here
   ```
3. The `.env` file is already added to `.gitignore` to prevent accidentally committing your API key

### Weather API Key

This application uses the Weatherbit API. To use it:

1. Register at [Weatherbit](https://www.weatherbit.io/) to obtain an API key
2. Add your API key to the `.env` file as described above
3. The application will automatically load the API key from the environment variables

## Features

- **Location Search**: Search for weather by city name, ZIP code, or geolocation
- **Current Conditions**: View current temperature, humidity, wind speed, and more
- **Forecasts**: Access hourly, daily, and weekly weather forecasts
- **Weather Maps**: Visualize weather patterns on interactive maps
- **Responsive Design**: Access weather information on any device