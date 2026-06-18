# 🌤️ Skies — Weather App

A clean, city-search weather application built with HTML, CSS, and JavaScript, using the **OpenWeatherMap API** to fetch live weather data. This project was developed as part of my internship assignment.

🔗 **Live Demo:** [https://israrservices.github.io/Weather-Ap/weather-app.html](https://israrservices.github.io/Weather-Ap/weather-app.html)

---

## 📌 Overview

Search any city in the world and instantly see its current weather conditions — temperature, humidity, wind speed, visibility, pressure, sunrise/sunset times, and a live-updating weather icon, all fetched in real time from a public weather API.

---

## ✨ Features

- 🔍 **City Search** — Look up live weather for any city by name
- 🌡️ **Live Metrics** — Temperature, "feels like" temperature, humidity, wind speed, visibility, and atmospheric pressure
- 🎨 **Dynamic UI** — The card's background glow shifts color based on the actual weather condition (clear, cloudy, rainy, snowy, stormy, misty)
- 🌅 **Sunrise & Sunset** — Local sunrise/sunset times calculated using the city's timezone offset
- ⚠️ **Error Handling** — Clear feedback for invalid city names or network issues
- 📱 **Responsive Design** — Works smoothly on both desktop and mobile

---

## 🛠️ Tech Stack

- **HTML5** — structure
- **CSS3** — styling, animations, and responsive layout
- **Vanilla JavaScript** — API calls, DOM manipulation, and dynamic rendering
- **OpenWeatherMap API** — live weather data source

No frameworks, no build tools — a single self-contained HTML file.

---

## 🚀 How to Run

1. Clone this repository
2. Open `weather-app.html` in any modern browser
3. Search for a city to see live weather data

> **Note:** Since the app makes API calls, it works best when opened via a live server or hosted (e.g. GitHub Pages) rather than directly from the file system, to avoid browser CORS restrictions.

---

## 📋 Project Structure

```
weather-app.html   → Full app (search UI + API integration + styling)
```

---

## 🔮 Future Improvements

- Add a 5-day forecast view
- Support for geolocation-based "weather near me"
- Unit toggle (Celsius / Fahrenheit)
- Search history / favorite cities

---

## 📄 License

This project was built for educational/internship assignment purposes.
