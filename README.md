# Hardware Hustle — Smart Class Automation System (3rd Place)

<!-- Drag and drop your first image (certificate or project photo) on the line below -->

<img width="2622" height="1475" alt="IMG_4724 copy" src="https://github.com/user-attachments/assets/916e8d03-ca50-426f-9e05-c5c214ecc3f2" />


---

## About the Hackathon
This repository documents my **very first hackathon**, **Hardware Hustle**—an IoT hardware hackathon conducted by **RoboCET** and **IET On Campus CET** on **7 March** at the **College of Engineering Trivandrum**.

Working alongside my teammate **Srisanth T**, we chose to build a **Smart Class Automation System** using an **ESP32**. Even as first-time participants running into plenty of hardware and software hurdles, we managed to secure **Third Place**!

---

## Mistakes & Lessons Learned
Since this was our first hardware hackathon, we made several classic beginner mistakes that taught us valuable practical lessons:

- **Power Overload & Constant Resets:** We powered everything directly from the **ESP32** using only a laptop USB cable, without an external power supply. When we connected relays and other loads directly to the ESP32, the power draw exceeded the board's pin limits—causing the ESP32 to repeatedly brown out and reset mid-project.
- **16×2 LCD Pinout & I2C Pivot:** We initially tried wiring a bare parallel **16×2 LCD display** straight to the ESP32 without checking the available pins and pinout diagram properly. We realized the limitation during the event, sourced an **I2C 16×2 LCD module** on the spot, and switched over to keep moving forward.
- **Cramped Breadboard Layout:** We only brought a single small breadboard, so every component and jumper wire ended up tightly squished together—making debugging and rewiring much harder under hackathon time pressure.
- **Jumping Into Blynk IoT Unprepared:** We hadn't learned the IoT platform beforehand and tried using **Blynk IoT** on the fly during the event, which led to setup errors and a messy integration. That mistake pushed us to properly study Blynk afterward—so by our next hackathon, we understood the platform well and executed it smoothly.

---

## Team
- **Arun Krishna U**
- **Sreesanth T**

---

## Hackathon Moments
<!-- Drag and drop the photo of you and Srisanth working together at the hackathon on the line below -->
<img width="5712" height="4284" alt="IMG_4701" src="https://github.com/user-attachments/assets/f1e384b9-d8ee-475b-82c1-2e2f06aeae5a" />

