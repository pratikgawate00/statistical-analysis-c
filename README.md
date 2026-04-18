# Smart-Irrigation-System-IoT

# 🌱 Smart Irrigation System using ESP8266 (IoT)

## 📌 Overview

This project monitors soil moisture levels and alerts the user when water is needed. It can be extended to automatically control irrigation systems.

## ⚙️ Components Used

* ESP8266 (NodeMCU)
* Soil Moisture Sensor
* Buzzer
* Jumper Wires
* Power Supply

## 🔌 Working Principle

* Soil moisture sensor detects water level in soil
* ESP8266 reads analog data
* If soil is dry → buzzer alerts
* Data can be sent to IoT dashboard


## 💻 Sample Code

#define SOIL_PIN A0
#define BUZZER_PIN D2

void setup() {
  Serial.begin(9600);

  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, LOW); 

  Serial.println("Soil Moisture + Buzzer System...");
}

void loop() {
  int soilValue = analogRead(SOIL_PIN);  // 0–1023

  Serial.print("Soil Value: ");
  Serial.println(soilValue);

  if (soilValue > 700) {   // Dry soil
    Serial.println("DRY → Buzzer ON");
    digitalWrite(BUZZER_PIN, HIGH);
  } else {                 // Wet soil
    Serial.println("WET → Buzzer OFF");
    digitalWrite(BUZZER_PIN, LOW);
  }

  delay(500);
}



## 👨‍💻 Author

Pratik Gawate
