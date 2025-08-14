# Smart-Shopping-Trolley-That-Follows-The-Customer
An **IoT-based autonomous trolley** that follows the customer using ultrasonic sensors and Arduino Uno, reducing the need to push or pull during shopping.    This prototype was designed, built, and tested as a hardware project, with complete documentation and presentation linked below.
# 🛒 Smart Shopping Trolley

An **IoT-based autonomous trolley** that follows the customer using ultrasonic sensors and Arduino Uno, reducing the need to push or pull during shopping.  

This prototype was designed, built, and tested as a hardware project, with complete documentation and presentation linked below.

## Project Documents
- [📑 Project Presentation (Google Drive)](https://docs.google.com/presentation/d/1_T4jHeleOCN6m6Yp6KJtEYjtqvzHV_7d/edit?usp=drive_link&ouid=113627103148079390144&rtpof=true&sd=true)

https://docs.google.com/presentation/d/1_T4jHeleOCN6m6Yp6KJtEYjtqvzHV_7d/edit?usp=drive_link&ouid=113627103148079390144&rtpof=true&sd=true

## Hardware Components
- Arduino Uno
- 1–2 × HC-SR04 Ultrasonic Sensors
- L298N Motor Driver
- 2 × DC Gear Motors with Wheels
- 7–12V Battery Pack
- Chassis & Wiring

## Working Principle
1. Ultrasonic sensors measure the distance from the user.
2. If the distance is within a set range (e.g., 20–50 cm), the trolley moves forward.
3. If the user stops or moves too far, the trolley stops.
4. (Optional) Sensors can be added for obstacle avoidance.


## Code Snippet
```cpp
if (distance > 20 && distance < 50) {
  motorLeft.run(FORWARD);
  motorRight.run(FORWARD);
} else {
  motorLeft.run(RELEASE);
  motorRight.run(RELEASE);
}

Project File: https://docs.google.com/presentation/d/1_T4jHeleOCN6m6Yp6KJtEYjtqvzHV_7d/edit?usp=drive_link&ouid=113627103148079390144&rtpof=true&sd=true
