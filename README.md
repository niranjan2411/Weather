# 🌦️ Weather Report from PIN Code  

This project is a simple **AJAX-based web application** that allows users to enter an **Indian PIN code**, fetches the **city name** using the India Post API, converts the city into **latitude/longitude** using a free geocoding API, and finally retrieves **real-time temperature** using the Open-Meteo Weather API — all without requiring any API keys.  

---
## 🔗 Live Demo  
You can try the project here:  
👉 [**Weather Report Live Demo**](https://niranjan2411.github.io/Weather/)  

## 📌 Features  
- ✅ **Enter PIN Code** → Fetches city name dynamically  
- ✅ **City Name Display** → Shows the district/city from the PIN code  
- ✅ **Real-time Weather** → Fetches current temperature in °C  
- ✅ **Enter Key Support** → Works on pressing Enter (no need to click button)  
- ✅ **No API Key Needed** → 100% free to use  

---

## 🛠️ Technologies Used  
- **HTML5** – Structure  
- **CSS3** – Basic styling (inline)  
- **JavaScript (Vanilla)** – Fetch API, Event Listeners  
- **AJAX** – To call REST APIs dynamically  

---

## 🌐 APIs Used  
1. **India Post PIN Code API** – Get city/district from pincode  
   - `https://api.postalpincode.in/pincode/{PINCODE}`  

2. **Geocode.maps.co API** – Convert city → latitude/longitude  
   - `https://geocode.maps.co/search?q={CITY},India`  

3. **Open-Meteo Weather API** – Get current temperature from lat/lon  
   - `https://api.open-meteo.com/v1/forecast?latitude={LAT}&longitude={LON}&current_weather=true`  

---

## 🚀 How to Run  
1. **Download or copy** the code and save it as `weather_report.html`  
2. **Open** the file in any modern web browser (Chrome, Firefox, Edge)  
3. **Enter a valid Indian PIN Code** (e.g., `110001`, `522007`)  
4. **Press Enter** or click the **Get Weather** button  
5. View **City Name** and **Current Temperature** displayed on screen

   #YOU CAN ALSO VISIT THIS LINK TO VIEW THE WEBSITE - [LIVE DEMO](https://niranjan2411.github.io/Weather/)

---

## 📷 Example Output  
Enter PIN Code: 522007
City: Guntur
Temperature: 29 °C


---

## 📌 Future Improvements  
- Add a **loading spinner** while data is being fetched  
- Show **error messages** more clearly if APIs fail  
- Support **global ZIP codes** (not just Indian PIN codes)  
- Add **better styling** (separate CSS file + responsive design)  
