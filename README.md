Through-Wall Motion Detection with Two ESP32-C3 Boards + OLED | WiFi CSI Sensing Tutorial

Can two cheap ESP32-C3 boards detect someone moving behind a wall? Yes — using WiFi Channel State Information (CSI). No camera, no radar module, no cloud service.

In this video I show how I built a working through-wall motion detector using:

2× ESP32-C3 boards (Board A with OLED, Board B headless)

1× 64×128 SSD1306 OLED display (I2C: SDA=GPIO7, SCL=GPIO6)

Red LED (GPIO3) for motion, green LED (GPIO4) for idle

ESPectre Arduino library — no MAC addresses to configure

What it does: When the room is still, the OLED shows Idle and the green LED is on. When someone walks between the boards — even behind a wall — the display switches to Motion, the red LED lights up, and the movement score rises above the threshold.

How it works: WiFi uses 2.4 GHz radio waves. Drywall and wood are mostly transparent to them. A moving body disturbs those waves, and the ESP32 captures that disturbance as CSI — changes in amplitude and phase across WiFi subcarriers. ESPectre turns that into a motion score. The score is compared against a threshold (default ~0.2). Score > threshold = motion.

Important limits:

Detects motion, not position or identity

Thresholds are environment-dependent — retune after moving boards or furniture

Drywall and wood work well; reinforced concrete and metal foil insulation block the signal

Keep the room still for ~15 seconds after power-on to calibrate

Hardware wiring (Board A):

Component	ESP32-C3 Pin
OLED VCC	3.3V
OLED GND	GND
OLED SDA	GPIO 7
OLED SCL	GPIO 6
Red LED (+)	GPIO 3 (via 330Ω to GND)
Green LED (+)	GPIO 4 (via 330Ω to GND)
Software:

Arduino IDE + ESP32 board package (Arduino-ESP32 core 3.x)

Libraries: ESPectre, Adafruit SSD1306, Adafruit GFX

Flash receiver sketch to Board A, transmitter sketch to Board B

Change only WiFi SSID, password, and board name (BOARD-A / BOARD-B)

Placement tips: 2–5 meters apart, chest height, opposite sides of the wall or at both ends of the detection area. Avoid metal objects.

Next steps if you want to go further: more nodes (ESP32-S3), multi-link CSI fusion, Radio Tomographic Imaging (RTI) for localization, or CSI + neural network for pose estimation.

Links:

ESPectre library: [link]

Code (Board A / Board B): [link]

Arduino IDE: https://www.arduino.cc/en/software

Chapters:
0:00 Intro
0:20 What it does
0:45 How it works
1:15 Hardware
1:50 Software setup
2:30 Calibration and testing
3:10 Placement tips
3:35 Outro

Tags: ESP32, ESP32-C3, WiFi sensing, WiFi CSI, through-wall motion detection, ESPectre, Arduino, OLED, motion detection, RF sensing, Channel State Information, DIY radar, ESP-NOW
