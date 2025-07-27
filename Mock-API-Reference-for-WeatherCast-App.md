# WeatherCast API

This API document provides a simple REST API that provides real-time weather data based on city name or coordinates.

## Authentication

> No authentication is required for the free version. For premium usage, an `API_KEY` must be provided in the header.

```http
GET /weather?city=London
x-api-key: YOUR_API_KEY
```
## Endpoints

### `GET /weather`

Fetch weather data by city name.

**Query Parameters:**

| Name     | Type   | Description        |
|----------|--------|--------------------|
| `city`   | string | Name of the city   |

**Response:**

```json
{
  "city": "London",
  "temperature": 22.5,
  "description": "Sunny",
  "humidity": 55
}
```
### `GET /weather/coordinates`

Fetch weather by latitude and longitude.

```http
GET /weather/coordinates?lat=51.51&lon=-0.13
```

---

## Error Codes

| Code | Message                  |
|------|--------------------------|
| 400  | Invalid request          |
| 401  | Missing/invalid API key |
| 404  | City not found           |

---

## Sample Usage (Node.js)

```js
const axios = require('axios');
const response = await axios.get('https://api.weathercast.io/weather?city=London');
```
    
