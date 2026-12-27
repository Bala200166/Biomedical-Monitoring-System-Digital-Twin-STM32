# Biomedical Monitoring System (Digital Twin using STM32)

A **real-time biomedical monitoring prototype** integrating **Digital Twin (DT)** and **IoT** technologies to explore applications in emergency patient monitoring.

Built using an **STM32 microcontroller**, **biomedical sensors**, and a **NodeMCU IoT module** for cloud data visualization.

---

## Résumé du projet — Français

Projet personnel de développement d'un prototype de système de surveillance biomédicale en temps réel, basé sur un microcontrôleur STM32 et intégrant les technologies de jumeau numérique et d'IoT.

**Compétences techniques mobilisées :**

- Programmation en C embarqué sur STM32
- Interfaçage de capteurs de température, de respiration et de pouls
- Acquisition et transmission de données
- Communication UART
- Intégration du module IoT NodeMCU
- Interfaçage d'un écran LCD
- Commande d'un système d'alarme et de relais
- Intégration matériel-logiciel

Prototype expérimental réalisé à des fins d'apprentissage et de recherche, non destiné à un usage clinique.


---
## Hardware Prototype

![Biomedical System Prototype](Biomedical_system_prototype.jpg)

*STM32-based biomedical monitoring prototype integrating respiratory sensor, pulse sensor, NodeMCU IoT module, LCD display, relay-based alarm system, and wearable smart-mask interface.*

##  Overview
Each patient is assigned a **Digital Twin–based Augmented Vision (AV) code**, allowing doctors to view their real-time physiological state.  
The prototype explores approaches to supporting emergency patient monitoring, **priority-based emergency care**, and **remote patient tracking**.

---

##  Key Components
- **Sensors:** Body Temperature, Respiratory, Pulse  
- **Microcontroller:** STM32 (Embedded C)  
- **IoT:** NodeMCU for cloud connectivity  
- **Display:** LCD & Alarm Unit for alerts  

---

##  Features
- Real-time data monitoring and transmission  
- Cloud-based Digital Twin visualization  
- Priority detection (Red/Orange/Green severity levels)  
- Augmented Vision (AV) code for patient identification  

---
##  Block Diagram

### Wearable Sensor Unit
![Block Diagram](Blockdiagram.png)  
*(Example diagram showing STM32, sensors, and IoT interface)*

---

##  Hardware Requirements
1. **STM32 Microcontroller**  
2. **Body Temperature Sensor**  
3. **Respiratory Sensor**  
4. **Pulse Sensor**  
5. **NodeMCU IoT Module**  
6. **Liquid Crystal Display (LCD)**  
7. **Alarm/Buzzer Unit**  
8. **Power Supply Unit**

---

##  Software & Tools
- **STM32CubeIDE** – Development and debugging  
- **Embedded C Language** – Firmware programming    
- **MATLAB / Simulink (optional)** – Data visualization and simulation

 ## Technical Skills Demonstrated

- STM32 Microcontroller Programming
- Embedded C Development
- Sensor Interfacing
- UART Communication
- IoT Data Transmission
- LCD Display Interfacing
- Relay and Alarm Control
- Real-Time Monitoring Systems
- Biomedical Embedded Systems
- Hardware–Software Integration


##  Future Enhancements
- CNN-based predictive analysis  
- Integration of ECG & SpO₂ sensors  
- BLE-based wireless communication  

---

## Potential Applications

- ICU Patient Monitoring
- Emergency Patient Prioritization
- Remote Healthcare Monitoring
- Smart Hospital Systems
- Digital Twin Healthcare Platforms

---

## Repository Contents

- Source Code
- Block Diagram
- Hardware Prototype Images
- Project Report
- [Demonstration Videos](Demo_Videos)

---
  
## Author

**Sakthivel Balakumar**  
Final-Year Master's Student (Bac+5) in Embedded Systems  
ISEP Paris, France 

---

GitHub: https://github.com/Bala200166

---

##  License
Independent project for learning and research in embedded systems.  
Reuse allowed with credit. Commercial use prohibited.
