# motor-guard
IoT Based Three Phase Motor Protection and Monitoring System
#include <WiFi.h>
#include <PubSubClient.h>

// WiFi configuration
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

// MQTT demonstration broker
const char* mqtt_server = "broker.hivemq.com";

WiFiClient espClient;
PubSubClient client(espClient);

// Motor monitoring demonstration values
float voltage = 415.0;
float current = 5.0;
float temperature = 35.0;

String motorStatus = "NORMAL";

void connectWiFi() {
  WiFi.begin(ssid, password);

  Serial.print("Connecting to WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected!");
}

void reconnectMQTT() {
  while (!client.connected()) {
    Serial.print("Connecting to MQTT...");

    String clientId = "MotorGuard-" +
                      String((uint32_t)ESP.getEfuseMac(), HEX);

    if (client.connect(clientId.c_str())) {
      Serial.println("Connected!");
    } else {
      Serial.print("Failed. State: ");
      Serial.println(client.state());
      delay(3000);
    }
  }
}

void checkMotorCondition() {

  if (voltage < 380 || voltage > 440 ||
      current > 10 ||
      temperature > 70) {

    motorStatus = "FAULT";
  }
  else {
    motorStatus = "NORMAL";
  }
}

void sendMotorData() {

  char payload[200];

  snprintf(payload, sizeof(payload),
    "{\"voltage\":%.1f,"
    "\"current\":%.2f,"
    "\"temperature\":%.1f,"
    "\"status\":\"%s\"}",
    voltage, current, temperature,
    motorStatus.c_str());

  client.publish("motorguard/motor1/data", payload);

  Serial.println(payload);
}

void setup() {

  Serial.begin(115200);

  connectWiFi();

  client.setServer(mqtt_server, 1883);

  reconnectMQTT();
}

void loop() {

  if (!client.connected()) {
    reconnectMQTT();
  }

  client.loop();

  // SIMULATED readings for software testing only.
  // Replace with properly isolated sensor interfaces
  // after hardware specifications are verified.

  voltage = random(400, 431);
  current = random(3, 9);
  temperature = random(30, 65);

  checkMotorCondition();

  sendMotorData();

  delay(3000);
}
