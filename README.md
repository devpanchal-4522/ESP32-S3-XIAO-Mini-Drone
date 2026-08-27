# Custom ESP32-S3 Micro Quadcopter

A compact and agile micro quadcopter built around an ESP32-S3 XIAO functioning as a fully capable flight controller. By successfully adapting and running Betaflight firmware on the ESP32 architecture, this project demonstrates a deep dive into embedded systems design, sensor integration, and custom hardware power delivery.

>  Key Features:
* **Betaflight on ESP32:** Leverages the processing power of the ESP32-S3 running Betaflight firmware to rapidly parse MPU6050 IMU data, computing precise roll, pitch, and yaw corrections for locked-in flight dynamics.
* **High-Performance Drive System:** Utilizes a custom-designed MOSFET-based motor driver to efficiently command the 8520 coreless brushed motors, delivering rapid throttle response and optimal thrust from a 1S setup.
* **Ultra-Low Latency Link:** Integrates an ExpressLRS (ELRS) receiver for a robust, high-refresh-rate radio connection, ensuring instantaneous input response from the ELRS pocket transmitter.
* **Optimized Micro Chassis:** Built around a lightweight QX95 brushed drone frame, ensuring resilience during testing and an ideal thrust-to-weight ratio powered by a high-discharge 30C 1S LiPo.

>  Hardware Stack:
* **Microcontroller:** ESP32 S3 XIAO
* **Sensors:** MPU 6050 (6-axis Gyroscope & Accelerometer)
* **Drive System:** 4x 8520 Coreless Motors + Custom MOSFET Motor Driver
* **Power System:** 1S LiPo Battery 30C
* **Frame:** QX95 Brushed Drone Frame
* **Connectivity:** ELRS Receiver & ELRS Pocket Transmitter

>  Use Cases:
Designed primarily as an experimental flight platform for embedded systems testing, including:
* Custom PID tuning and flight controller algorithm development
* Indoor and outdoor proximity flying
* Low-cost, programmable educational UAV architecture

>  Acknowledgements:
A special thanks to **Max Imagination** for the invaluable guidance and resources on successfully installing and configuring Betaflight firmware onto the ESP32 hardware ecosystem.

**Timespan:** 07/2025 - 10/2025 
