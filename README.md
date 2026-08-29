# 🚦 Traffic Management System

A beginner-friendly **Traffic Management System prototype** built with **HTML, CSS and JavaScript**.

## Features
- Traffic dashboard
- Low / Medium / High traffic simulation
- Simulated vehicle counts
- Dynamic traffic bars
- Traffic-light visualization
- Signal countdown timer
- Emergency vehicle priority
- Automatic busiest-road detection
- Activity log
- Responsive design
- No external libraries

## Technologies
HTML5 • CSS3 • JavaScript • DOM Manipulation • Responsive Web Design

## Project Structure
```text
traffic-management-system/
├── index.html
├── style.css
├── script.js
└── README.md
```

## How to Run
1. Download or clone the repository.
2. Open `index.html` in a browser.
3. Use the dashboard controls.
4. For easier development, open the folder in VS Code and optionally use Live Server.

## Logic
Traffic is simulated rather than collected from real sensors.

- Low: about 5–19 vehicles
- Medium: about 20–44 vehicles
- High: about 45–79 vehicles

Signal duration:
- 50+ vehicles → 30 seconds
- 30–49 vehicles → 20 seconds
- Below 30 → 12 seconds
- Emergency vehicle → 30-second priority green signal

The **Simulate Traffic** button generates values for all four roads and selects the busiest one.

## Important Note
This is an **academic software prototype**, not a real traffic-control system. It does not connect to real traffic lights, CCTV, GPS, sensors, emergency services or city infrastructure.

## Future Improvements
- Real-time traffic APIs
- Camera-based vehicle detection
- Machine-learning traffic prediction
- Map integration
- Database storage
- Multiple intersections
- Arduino/IoT sensor integration
- Historical traffic analytics

## Portfolio Description
> **Traffic Management System — Web Prototype**
>
> A beginner-friendly web-based prototype that demonstrates traffic prioritization using simulated traffic data. The system analyzes vehicle volume, adjusts simulated signal timing, identifies the busiest road and provides emergency-vehicle priority. Built using HTML, CSS and JavaScript.

**Project Status:** Completed Prototype
