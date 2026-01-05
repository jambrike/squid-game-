#include <Servo.h>

Servo myServo;

bool running = true;
int pos = 0;
int direction = 1; // 1 = forward, -1 = backward

void setup() {
  Serial.begin(9600);
  myServo.attach(9);
  Serial.println("System online. Type 'start' or 'stop'.");
}

void loop() {
  // Check for terminal input
  if (Serial.available() > 0) {
    String command = Serial.readStringUntil('\n');
    command.trim();

    if (command == "stop") {
      running = false;
      Serial.println("Servo halted.");
    } 
    else if (command == "start") {
      running = true;
      Serial.println("Servo resumed.");
    } 
    else {
      Serial.println("Unknown command.");
    }
  }

  // Servo motion logic
  if (running) {
    myServo.write(pos);
    pos += direction;

    if (pos >= 180 || pos <= 0) {
      direction = -direction;
    }

    delay(15);
  }
}
