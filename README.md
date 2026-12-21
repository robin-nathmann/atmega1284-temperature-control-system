# Temperature Control System (ATmega1284)

🌐 **Language:** [English](#english) | [Deutsch](#deutsch)

---

## English

Development of a microcontroller-based temperature control system on an ATmega1284 as part of a student research project.

### Overview

The system measures the actual temperature of a controlled system (first-order lag element with dead time / PT1Tt) via a digital temperature sensor and regulates a heating element through an external power stage.
In addition, the system includes a user interface for operating the controller.

### Hardware Setup

* **Microcontroller:** AVR ATmega1284P (on STK600 development board)
* **Sensors:** Bosch BME280 (connected via I2C / TWI)
* **Power Stage:** External MOSFET switching stage to drive the heating element
* **User Interface:** 3-digit 7-segment display and two pushbuttons
* **Diagnostics:** UART interface to an external PC for telemetry and error codes

### Software Features

* **Control:** Discrete-time controller to maintain the setpoint temperature
* **Actuators:** PWM driver for controlling the electrical components
* **Sensors:** BME280 and I2C drivers with timeout monitoring and measurement plausibility checks
* **User Interface:** State machine and display driver
* **Communication:** UART driver for transmitting measurement and system data
* **Safety:** Hardware Watchdog Timer (WDT)
* **Configuration:** Parameters can be configured via `config.h`

### Documentation & Included Files

* **Research Paper (German, PDF):** [Studienarbeit_RobinNathmann_Temperaturregelsystem.pdf](Studienarbeit_RobinNathmann_Temperaturregelsystem.pdf)
* **Presentation Slides (German, PDF):** [Kolloquium_Studienarbeit_RobinNathmann_Temperaturregelsystem.pdf](Kolloquium_Studienarbeit_RobinNathmann_Temperaturregelsystem.pdf)
* **Python Script:** For determining the system dead time
* **MATLAB Script:** For identifying the remaining system parameters
* **Simulink Model:** Simulation of the control loop
* **Raw Data:** Measurement data recorded using a thermal chamber

### Build & Flash

1. Clone the repository.
2. Install Microchip Studio and, if required, Python and MATLAB/Simulink.
3. Open `/firmware/Temperaturregelsystem.atsln` with Microchip Studio.
4. Compile the project using Microchip Studio.
5. Flash the output to the ATmega1284 via Microchip Studio.

### Pinout

* **PWM Heating Element:** PD5
* **PWM Fan:** PD7
* **I2C:** PC0 (SCL) & PC1 (SDA)
* **UART:** PD0 (RX) & PD1 (TX)
* **GPIO for Display/Buttons:** Freely configurable in `config.h`

---

## Deutsch

Entwicklung eines mikrocontrollerbasierten Temperaturregelsystems auf einem ATmega1284 im Rahmen einer Studienarbeit.

### Überblick

Das System erfasst die Ist-Temperatur einer Regelstrecke (PT1 mit Totzeit) über einen digitalen Temperatursensor und regelt ein Heizelement über eine extern aufgebaute Leistungsstufe.
Zudem umfasst das System eine Benutzerschnittstelle zur Bedienung des Reglers.

### Hardware-Setup

* **Mikrocontroller:** AVR ATmega1284P (auf STK600 Entwicklungsboard)
* **Sensorik:** Bosch BME280 (angebunden über I2C / TWI)
* **Leistungsstufe:** Externe MOSFET-Schaltstufe zur Ansteuerung des Heizelements
* **Benutzerschnittstelle:** 3-stellige 7-Segment-Anzeige sowie zwei Taster 
* **Diagnose:** UART-Schnittstelle zu externem Rechner für Telemetrie und Fehlercodes

### Software-Features

* **Regelung:** Zeitdiskreter Regler zum Halten des Soll-Wertes
* **Aktuatorik:** PWM-Treiber zur Ansteuerung der elektrischen Komponenten
* **Sensorik:** BME280- und I2C-Treiber mit Timeout-Überwachung und Plausibilitätsprüfung der Messdaten
* **Benutzerschnittstelle:** Zustandsautomat und Display-Treiber
* **Kommunikation:** UART-Treiber zur Übermittlung der Mess- und Systemdaten
* **Safety:** Hardware-Watchdog (WDT)
* **Konfiguration:** Parameter lassen sich über die `config.h` konfigurieren

### Dokumentation & Mitgeliefert

* **Ausarbeitung (PDF):** [Studienarbeit_RobinNathmann_Temperaturregelsystem.pdf](Studienarbeit_RobinNathmann_Temperaturregelsystem.pdf)
* **Präsentation (PDF):** [Kolloquium_Studienarbeit_RobinNathmann_Temperaturregelsystem.pdf](Kolloquium_Studienarbeit_RobinNathmann_Temperaturregelsystem.pdf)
* **Python-Skript:** Zur Ermittlung der Totzeit
* **MATLAB-Skript:** Zur Ermittlung der weiteren Systemparameter
* **Simulink-Modell:** Simulation des Regelkreises
* **Rohdaten:** Messdaten bei einer Thermobox

### Build & Flash

1. Repository klonen.
2. Microchip Studio und ggf. Python und MATLAB/Simulink installieren.
3. `/firmware/Temperaturregelsystem.atsln` mit Microchip Studio öffnen.
4. Projekt über Microchip Studio kompilieren.
5. Output über Microchip Studio auf den ATmega1284 flashen.

### Pin-Belegung

* **PWM Heizelement:** PD5
* **PWM Lüfter:** PD7
* **I2C:** PC0 (SCL) & PC1 (SDA)
* **UART:** PD0 (RX) & PD1 (TX)
* **GPIO für Display/Taster:** Lassen sich in der `config.h` frei konfigurieren
