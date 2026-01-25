#  Weather Forecasting Project using Python

This project is a simple weather forecasting application created using **Python**.  
It shows real-time weather information like temperature, humidity, and weather condition for a given city using an online weather API.

I built this project as part of my **internship learning**, to understand how APIs work and how Python can be used to fetch live data from the internet.

---

##  What I Learned from this Project

While building this project, I learned:
- How to use **APIs** in Python
- How to send requests using the **requests** library
- How to work with **JSON data**
- How to handle API responses properly
- How to display useful information in a clean way

---

## 🛠️ Tools & Technologies Used

- **Python**
- **Visual studio code**
- **Requests Library**
- **OpenWeatherMap API**

---

##  How the Code Works (Simple Explanation)

1. First, we import the `requests` library to make HTTP requests.
2. We define the **city name** and **API key**.
3. Then we create the API URL using the city name and API key.
4. The program sends a request to the weather API.
5. If the request is successful:
   - It gets the data in JSON format
   - Extracts temperature, humidity, and weather description
   - Displays the information in a readable format
6. If something goes wrong, it shows an error message.

---

## Sample Output

- City Name  
- Temperature (in °C)  
- Humidity (%)  
- Weather Description (clear, cloudy, rain, etc.)

---

##  Important Note

For security reasons, do **not upload your real API key** to GitHub.  
Always use:
```python
API_key = "YOUR_API_KEY"
