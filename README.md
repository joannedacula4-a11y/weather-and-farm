        Weather & Soil Moisture 

My Question:

What is the best day for spraying and watering my crops this week?

API 1: Open-Meteo Forecast API
Used for: daily max/min temperature, daily precipitation, hourly soil temperature (0cm), hourly soil moisture (0 to 1cm).
Example Request URL:
https://api.open-meteo.com/v1/forecast?latitude=7.4236&longitude=122.5886&start_date=2026-12-07&end_date=2026-12-13&daily=temperature_2m_max,temperature_2m_min,precipitation_sum&hourly=temperature_2m,soil_temperature_0cm,soil_moisture_0_to_1cm&timezone=auto

API 2: Open-Meteo Air Quality API
Used for: hourly PM2.5 for Chart 3.
Example Request URL:
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=7.4236&longitude=122.5886&start_date=2026-12-07&end_date=2026-12-13&hourly=pm2_5&timezone=auto

Live App
Live app link (Vercel): https://weather-and-soil-moisture-8riuokmmx-joannedacula4-a11y.vercel.app/
