# Battery-Management-System
A Lithium-Polymer (LiPo) Battery Management System designed for safe and efficient operation. It monitors voltage, current, and temperature in real time, provides overcharge and overcurrent protection, and implements cell balancing to improve performance and battery lifespan.

---

## Overview

This project focuses on designing a reliable BMS capable of monitoring key battery parameters such as voltage, current, and temperature. The system ensures safe operation, improves battery lifespan, and enables performance analysis using IoT-based data logging.

---

## Features

- Real-time monitoring of:
  - Cell voltage and pack voltage
  - Current
  - Temperature  
- Over-current protection using MOSFET switching  
- Cell balancing to reduce voltage imbalance  
- Arduino-based embedded control system  
- IoT integration using ThingSpeak for cloud data logging  
- Data analysis using Excel and MATLAB  

---

## Hardware Components

- Arduino microcontroller  
- LFP / LiPo battery pack (2-cell configuration)  
- Voltage, current, and temperature sensors  
- IRLZ44N MOSFET (protection circuit)  
- 2N2222 transistor (gate driver)  
- XL4015 DC-DC buck converter  
- CC–CV charging module  
- Capacitors and supporting circuitry  

*(Based on design details from slide 23)* :contentReference[oaicite:0]{index=0}  

---

## Methodology

1. Perform controlled charge–discharge cycles  
2. Measure voltage, current, temperature, and capacity  
3. Collect and log data using Arduino  
4. Analyze charge–discharge curves  
5. Design BMS parameters:
   - Voltage thresholds  
   - Protection limits  
   - Balancing logic  

*(Workflow derived from methodology diagram on slide 13)* :contentReference[oaicite:1]{index=1}  

---

## Data Flow

- Sensor data → Arduino (ADC reading)  
- Arduino → Serial communication  
- Python → Upload to ThingSpeak  
- ThingSpeak → Export to Excel  
- Excel → MATLAB for visualization  

*(From slides 25–26)* :contentReference[oaicite:2]{index=2}  

---

## Results

- Successful real-time monitoring of all parameters  
- Accurate data logging and visualization  
- Over-current protection triggered correctly  
- Cloud-based storage enabled long-term analysis  

*(Slide 29)* :contentReference[oaicite:3]{index=3}  

---

## Conclusion

A low-cost, embedded BMS with IoT integration was successfully developed. The system ensures safe battery operation, enables monitoring and protection, and demonstrates practical applicability for energy storage systems.

*(Slide 31)* :contentReference[oaicite:4]{index=4}  

---

## Applications

- Renewable energy systems  
- Electric vehicles (EVs)  
- UPS and backup systems  
- Portable electronics  

---

## Future Scope

- Advanced SOC/SOH estimation algorithms  
- Scaling for higher-capacity battery packs  
- Improved balancing techniques  
- Integration with EV systems  

*(Slide 14)* :contentReference[oaicite:5]{index=5}  

---

## Team

- Abhinav Racha Battuni  
- Abel Paul N  
- Annem Ganith Reddy  
- C V Shrenik Reddy  
- Latchupatni Bhavesh Naidu  

Mentor: Deepika P  

