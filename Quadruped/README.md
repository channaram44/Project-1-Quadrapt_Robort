# 🐕 Wi-Fi Controlled Quadruped Robot Using Arduino UNO R4 WiFi

A four-legged robotic system developed using **Arduino UNO R4 WiFi and 12 servo motors**. The robot can perform walking, backward movement, left and right turning, sitting, standing, and handshake movements.

The robot is controlled wirelessly through a web-based interface hosted directly on the Arduino UNO R4 WiFi. Users can connect to the same Wi-Fi network and control the robot using a smartphone, laptop, or computer browser.

---

## 🚀 Project Features

- **Wi-Fi Connectivity:** Connects to a Wi-Fi network using Arduino UNO R4 WiFi.
- **Web-Based Control:** Control the robot through a browser without installing an application.
- **Forward Movement:** Performs coordinated diagonal-pair leg movements.
- **Backward Movement:** Executes reverse walking movements.
- **Left Movement:** Performs left-side turning movements.
- **Right Movement:** Performs right-side turning movements.
- **Stand Position:** Moves the robot into a standing position.
- **Sit Position:** Moves the robot into a sitting position.
- **Handshake:** Performs a predefined handshake sequence.
- **Set Position:** Returns the servos to their 90-degree reference position.
- **Stop Command:** Provides a stop endpoint through the web interface.
- **LED Matrix Display:** Displays the robot's Wi-Fi IP address.

---

## 🛠️ Hardware Requirements

| Component | Quantity |
|---|---:|
| Arduino UNO R4 WiFi | 1 |
| Servo Motors (Body) | 4 |
| Servo Motors (Hip) | 4 |
| Servo Motors (Knee) | 4 |
| Quadruped Robot Frame | 1 |
| External Servo Power Supply | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |

**Total Servo Motors: 12**

---

## 🔌 Servo Motor Pin Connections

The robot uses 12 servo motors divided into three groups: Body, Hip, and Knee.

### 1. Body Servos

| Servo | Leg Position | Arduino Pin |
|---|---|---|
| servoBa1 | Front Right | D2 |
| servoBa2 | Front Left | D5 |
| servoBa3 | Back Right | D8 |
| servoBa4 | Back Left | D11 |

### 2. Hip Servos

| Servo | Leg Position | Arduino Pin |
|---|---|---|
| servoHa1 | Front Right | D3 |
| servoHa2 | Front Left | D6 |
| servoHa3 | Back Right | D9 |
| servoHa4 | Back Left | D12 |

### 3. Knee Servos

| Servo | Leg Position | Arduino Pin |
|---|---|---|
| servoKNa1 | Front Right | D4 |
| servoKNa2 | Front Left | D7 |
| servoKNa3 | Back Right | D10 |
| servoKNa4 | Back Left | D13 |

### Leg Configuration

Each leg contains three servo motors:

- Body Servo – Controls body/leg orientation.
- Hip Servo – Controls leg swinging movement.
- Knee Servo – Controls leg lifting movement.

---

## 💻 Software Requirements

- Arduino IDE
- Arduino UNO R4 WiFi Board Package
- WiFiS3 Library
- Servo Library
- ArduinoGraphics Library
- Arduino_LED_Matrix Library

### Required Libraries

```cpp
#include <WiFiS3.h>
#include <Servo.h>
#include <ArduinoGraphics.h>
#include <Arduino_LED_Matrix.h>
```

---

## 📡 Wi-Fi Configuration

Update your Wi-Fi credentials in the Arduino program:

```cpp
const char* wifiSSID = "YOUR_WIFI_NAME";
const char* wifiPASS = "YOUR_WIFI_PASSWORD";
```

The Arduino connects to the configured Wi-Fi network during startup.

After successful connection, the IP address is displayed in the Serial Monitor.

Example:

```text
Connecting to WiFi....
WiFi Connected
IP Address: 192.168.1.100
Quadruped Robot Started
```

Connect your computer or smartphone to the same Wi-Fi network.

Open the Arduino IP address in your browser:

```text
http://192.168.1.100
```

Replace the example IP address with the actual IP address displayed by your Arduino.
this is my ip IP Address : 192.168.29.242
---

## 🎮 Web-Based Robot Control

The Arduino hosts an HTTP server on port 80.

The web interface provides the following control buttons:

| Command | URL Endpoint | Function |
|---|---|---|
| SET | `/set` | Reset servo reference position |
| STAND | `/stand` | Stand up |
| FORWARD | `/forward` | Walk forward |
| BACKWARD | `/backward` | Walk backward |
| LEFT | `/left` | Turn/move left |
| RIGHT | `/right` | Turn/move right |
| HANDSHAKE | `/handshake` | Perform handshake |
| SIT | `/sit` | Sit down |

### Web Interface

The control interface is designed using HTML and CSS and served directly from the Arduino.

Features include:

- Responsive web design.
- Two-column control button layout.
- Color-coded movement buttons.
- Mobile and desktop browser compatibility.
- HTTP GET-based movement commands.

---

## ⚙️ Movement Control Logic

### Forward Walking

The robot uses diagonal leg coordination.

**Pair A:**
- Front Right
- Back Left

**Pair B:**
- Front Left
- Back Right

The movement sequence consists of:

1. Lift diagonal leg pair A.
2. Swing the hip servos.
3. Return pair A towards the ground.
4. Lift diagonal leg pair B.
5. Swing the opposite hip direction.
6. Return pair B towards the ground.

The sequence is repeated to generate forward walking motion.

### Backward Walking

Uses the same diagonal leg coordination as forward movement, but reverses the hip swing direction.

### Left and Right Movement

Uses predefined servo movements to produce directional body and leg motion.

### Sit and Stand

Gradually adjusts the hip and knee servo positions using incremental angle changes.

### Handshake

The robot maintains the other three legs in their reference positions while moving the front-right leg to perform a handshake sequence.

---

## 🔧 Movement Parameters

The following parameters control the walking movement:

```cpp
const int microSteps = 20;
const int liftAngle  = 20;
const int swingAngle = 20;
const int stepDelay  = 15;
```

| Parameter | Value | Description |
|---|---:|---|
| microSteps | 20 | Number of movement increments |
| liftAngle | 20° | Knee lifting angle |
| swingAngle | 20° | Hip swing angle |
| stepDelay | 15 ms | Delay between movement increments |

These parameters can be adjusted to experiment with movement speed and walking performance.

---

## 📂 Project Structure

```text
Quadruped-Robot/
│
├── Quadruped_Robot.ino
│
└── README.md
```

---

## 🚀 Installation and Execution

1. Clone or download this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the Arduino IDE.
3. Install the required Arduino libraries.
4. Select **Arduino UNO R4 WiFi** from the board menu.
5. Connect the Arduino using USB.
6. Update the Wi-Fi SSID and password.
7. Upload the program.
8. Open Serial Monitor at 115200 baud.
9. Check the assigned IP address.
10. Open the IP address in a browser.
11. Use the web interface to control the quadruped robot.

---

## ⚡ Power Supply and Safety

**Important:** Do not power all 12 servo motors directly from the Arduino 5V pin.

Use a suitable external regulated servo power supply.

Recommended precautions:

- Select a power supply based on the servo voltage and combined peak current requirements.
- Connect the external power supply GND to Arduino GND.
- Ensure stable power delivery during simultaneous servo movement.
- Use suitable wiring and connectors for servo current.
- Check servo mechanical limits before testing.
- Test movements with the robot supported before placing it on the ground.
- Keep an emergency power-disconnect method available.

---

## 🔍 Troubleshooting

| Problem | Possible Solution |
|---|---|
| Wi-Fi not connecting | Check SSID, password, and router compatibility |
| Robot not responding | Verify the Arduino IP and Wi-Fi connection |
| Servo vibration | Check power supply and common ground |
| Servo overheating | Check mechanical load and angle limits |
| Robot unable to stand | Check servo torque and leg alignment |
| Arduino resetting | Check external servo power and voltage stability |
| Slow movement | Adjust stepDelay and movement increments |

---

## 🔮 Future Improvements

- Real-time joystick control.
- Individual servo angle control through the web interface.
- Adjustable walking speed.
- Obstacle detection using ultrasonic sensors.
- Autonomous walking.
- Camera-based monitoring.
- Improved gait coordination.
- Real-time robot status monitoring.
- Emergency stop implementation.
- Inverse Kinematics (IK)-based leg movement.

---

## 👨‍💻 Technologies Used

- Arduino UNO R4 WiFi
- Embedded C/C++
- Servo Motor Control
- Wi-Fi Communication
- HTTP Communication
- HTML
- CSS
- Robotics and Gait Coordination

---

## 📜 License

This project is available for educational, research, and personal robotics development.

---

**Developed as an Embedded Systems and Robotics Project.**

🐕 **Quadruped Robot – Wi-Fi Based Robotic Motion Control**
