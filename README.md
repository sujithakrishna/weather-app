# 🌦️ Weather App

A simple and interactive Weather Application built using **HTML, CSS and JavaScript**, integrated with the OpenWeatherMap API to retrieve real-time weather information for different cities.

## 🚀 Features

- Search weather information by city name.
- Display real-time temperature in Celsius.
- Display humidity levels.
- Display wind speed.
- Dynamically update weather icons based on weather conditions.
- Handle invalid city names with an error message.
- Gradient-based weather card UI.
- Responsive search interface.

## 🛠️ Technologies Used

- **HTML5** – Application structure.
- **CSS3** – Styling, layout and gradient design.
- **JavaScript** – Application logic and API integration.
- **OpenWeatherMap API** – Real-time weather data.
- **VS Code** – Development environment.

## 📂 Project Structure

```text
weather-app/
│
├── index.html
├── style.css
├── script.js
│
└── images/
    ├── search.png
    ├── clear.png
    ├── clouds.png
    ├── rain.png
    ├── drizzle.png
    ├── mist.png
    ├── snow.png
    ├── humidity.png
    └── wind.png
```

## ⚙️ Installation and Setup

1. Clone this repository:

```bash
git clone https://github.com/sujithakrishna/weather-app.git
```

2. Navigate to the project directory:

```bash
cd weather-app
```

3. Open the project in Visual Studio Code.

4. Configure your OpenWeatherMap API key in `script.js`.

5. Open `index.html` using the VS Code Live Server extension.

## 🔑 API Integration

This application uses the OpenWeatherMap Current Weather Data API.

API Endpoint:

```text
https://api.openweathermap.org/data/2.5/weather
```

The application retrieves:

- City name
- Temperature
- Humidity
- Wind speed
- Weather conditions

API Documentation: https://openweathermap.org/current

## 🖥️ Application Workflow

1. User enters a city name.
2. JavaScript sends a request to the OpenWeatherMap API.
3. The API returns weather information in JSON format.
4. JavaScript extracts the required weather details.
5. The weather card updates dynamically.
6. An error message is displayed if the city is invalid.

## 📸 Screenshots

<img width="625" height="741" alt="image" src="https://github.com/user-attachments/assets/4e9fa036-af4d-4434-8c32-dc86d38c9514" />

<img width="641" height="758" alt="image" src="https://github.com/user-attachments/assets/bc83519e-b67a-4d6c-bf46-612cd4609136" />

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Working with asynchronous JavaScript.
- Fetching data using the Fetch API.
- Integrating third-party REST APIs.
- Handling JSON responses.
- Manipulating HTML elements using DOM methods.
- Implementing event listeners.
- Handling API errors.

## 👩‍💻 Author

**Sujitha V K**

GitHub: https://github.com/sujithakrishna

---

*Developed as a hands-on JavaScript project by following the GreatStack Weather App tutorial.*
