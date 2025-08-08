# BIOMETRIC-CAR-UNLOCKED
Project B: Biometric Car Unlock with Face &amp; Eye Blink Detection
🔑 Introduction

Modern vehicle security systems are evolving rapidly to keep pace with the demand for smarter, more secure, and more convenient access methods. Traditional keys and even keyless entry systems can be vulnerable to theft or duplication. To overcome these challenges, biometric-based access control is becoming a powerful and reliable solution.

This project introduces a biometric smart car unlocking system that operates in two secure verification stages:

1. Face Detection – The system identifies the authorized owner’s face using a camera and facial recognition algorithm.


2. Eye Blink Detection – After the face is successfully verified, the system waits for a double eye blink as a secondary confirmation.



Once both steps are completed successfully, a signal is sent to an Arduino microcontroller, which activates a servo motor to simulate unlocking the car door. This two-step verification enhances safety by ensuring that the user is not only physically present but also actively engaging with the system (through blinking).

This project is designed with real-world application in mind and can be expanded for actual car door control using relay modules and vehicle integration techniques. With the help of OpenCV, Arduino, and simple biometric logic, this system provides a futuristic, secure, and hands-free way to access a vehicle.
