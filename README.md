# ESI---EXP-08

# EXP 08 – IMPLEMENTATION OF A CLOUD-BASED IoT DEVICE CONTROL SYSTEM

**Name:** SIVACHARAN S
**Register Number:** 212225060267

## AIM
To control a device remotely through a cloud platform using Wi-Fi communication.

## HARDWARE / SOFTWARE TOOLS REQUIRED
- Arduino UNO R4 WiFi / ESP32 / ESP8266
- USB cable
- PC/laptop with Arduino IDE
- Wi-Fi network
- Relay module
- LED / DC load
- Breadboard
- Jumper wires
- Cloud platform (Blynk)

## CIRCUIT DIAGRAM
<img width="1536" height="1024" alt="Circuit diagram" src="https://github.com/user-attachments/assets/707cbbff-a867-45bf-92d3-786a3244d2ab" />

## PROCEDURE
### Step 1: Assemble the circuit
1. Place the Wi-Fi board, relay module, LED/load and breadboard on the bench.
2. Make the power and GND connections, keeping each module at its rated voltage.

### Step 2: Connect the relay module
1. Relay VCC → supply; relay GND → GND.
2. Relay input → a digital output pin of the board.
3. Connect the LED or low-voltage load through the relay contacts.
4. Do not connect mains voltage during lab testing.

### Step 3: Configure Wi-Fi
1. Enter the Wi-Fi SSID and password in the program.
2. Check that the board connects and gets an IP address.

### Step 4: Configure the cloud platform
1. Create a Blynk account and a new template/device.
2. Add a switch widget on virtual pin **V0**.
3. Copy the Template ID, Template Name and Auth Token into the program.

### Step 5: Upload the program
1. Include the Wi-Fi and Blynk libraries.
2. Click **Verify**, then **Upload**.

### Step 6: Run and verify
1. Open the Blynk dashboard or app.
2. Switch V0 **ON** and check that the LED/device turns ON.
3. Switch V0 **OFF** and check that it turns OFF.
4. Watch the Serial Monitor for the connection status.

## PROGRAM
```cpp
#define BLYNK_TEMPLATE_ID "TMPL3FC5OeIaF"
#define BLYNK_TEMPLATE_NAME "LED Control"
#define BLYNK_AUTH_TOKEN "YOUR_AUTH_TOKEN"

#define BLYNK_PRINT Serial

#include <WiFiS3.h>
#include <BlynkSimpleWifi.h>

char ssid[] = "YOUR_WIFI_NAME";
char pass[] = "YOUR_WIFI_PASSWORD";

BLYNK_WRITE(V0)
{
  int value = param.asInt();
  digitalWrite(LED_BUILTIN, value);
}

void setup()
{
  Serial.begin(115200);

  pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, LOW);

  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
}

void loop()
{
  Blynk.run();
}
```

## OUTPUT
https://github.com/user-attachments/assets/3767ff62-93f4-467e-82c5-7a1dc9634ca3

## RESULT
The cloud-based IoT device control system was implemented successfully. The device was switched ON and OFF remotely from the cloud dashboard over Wi-Fi, demonstrating IoT cloud connectivity and remote device control.
