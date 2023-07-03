# Circuit Diagram
<img src="https://github.com/D-Div-2023/D_6/assets/131358369/613560a0-9667-4f8f-839b-acd97cdcef1f" height=650px width=900px/>

# Code Used

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

#define stepPinHorizontal 3
#define dirPinHorizontal 2
#define stepPinVertical 5
#define dirPinVertical 4
#define buzzerPin 6

LiquidCrystal_I2C lcd(0x27, 16, 2);
enum ProcessStage
 {
  STARTUP,
  IN_PROCESS,
  STOPPED
};
ProcessStage stage = STARTUP;
void setup() {
  pinMode(stepPinHorizontal, OUTPUT);
  pinMode(dirPinHorizontal, OUTPUT);
  pinMode(stepPinVertical, OUTPUT);
  pinMode(dirPinVertical, OUTPUT);
  pinMode(buzzerPin, OUTPUT);

  lcd.begin(16, 2);
  lcd.backlight();
  lcd.print("Solar Panel");
  lcd.setCursor(0, 1);
  lcd.print("Cleaning System");
  delay(2000);
  lcd.clear();
}
void loop() {
  switch (stage) {
    case STARTUP:
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("System Startup");
      lcd.setCursor(0, 1);
      lcd.print("Please wait...");
      playTone(1000, 1000); // Play startup tone
      delay(2000);
      stage = IN_PROCESS;
      break;
      case IN_PROCESS:
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Cleaning in");
      lcd.setCursor(0, 1);
      lcd.print("progress");
      playTone(2000, 500); // Play in-process tone

      // Motor 1: Horizontal movement with additional delay
      digitalWrite(dirPinHorizontal, HIGH); // Enable horizontal motor to move in a particular direction

      for (int i = 0; i < 2; i++) { // Repeat the movement twice
        for (int x = 0; x < 800; x++) {
          digitalWrite(stepPinHorizontal, HIGH);
          delayMicroseconds(700);
          digitalWrite(stepPinHorizontal, LOW);
          delayMicroseconds(700);
        }
        delay(3000); // Additional delay after motor 1 movement
      }

      // Motor 2: Vertical movement
      digitalWrite(dirPinVertical, HIGH); // Enable vertical motor to move in a clockwise direction

      for (int x = 0; x < 800; x++) {
        digitalWrite(stepPinVertical, HIGH);
        delayMicroseconds(700);
        digitalWrite(stepPinVertical, LOW);
        delayMicroseconds(700);
      }
      delay(3000); // Delay after clockwise rotation of motor 2

      // Motor 2: Reverse vertical movement
      digitalWrite(dirPinVertical, LOW); // Enable vertical motor to move in an anti-clockwise direction

      for (int x = 0; x < 800; x++) {
        digitalWrite(stepPinVertical, HIGH);
        delayMicroseconds(700);
        digitalWrite(stepPinVertical, LOW);
        delayMicroseconds(700);
      }
      delay(3000); // Delay after anti-clockwise rotation of motor 2

      stage = STOPPED;
      break;

    case STOPPED:
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Cleaning Stopped");
      lcd.setCursor(0, 1);
      lcd.print("Please exit");
      playTone(1500, 1500); // Play stopped tone
      delay(2000);
      stage = STARTUP;
      break;
  }
}
void playTone(unsigned int frequency, unsigned long duration) {
  tone(buzzerPin, frequency, duration);
  delay(duration);
  noTone(buzzerPin);
}``