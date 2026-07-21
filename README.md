# Advanced Robotics Kitchen Timer (Sensor-Integrated)

An Arduino-based Robotic kitchen timer bot featuring tactile pre-set intervals and integrated ultrasonic sensor capabilities for real-time proximity detection.

 Core System Architecture
This project is built using a classic robotics **Sense-Think-Act** architecture loop to elevate it from a basic appliance into an intelligent, sensor-integrated safety device:

*   **Sense:** Active ultrasonic telemetry (HC-SR04) continuously scans the environment for spatial awareness and user proximity.
*   **Think:** An Arduino microcontroller runs embedded logic loops to process distance metrics and handle tactile input debouncing.
*   **Act:** The device triggers immediate real-time feedback via an LCD (16x2 I2C) interface and acoustic actuator alerts (piezo buzzer).

 Hardware Specifications
*   **Microcontroller:** Arduino Uno / Compatible MCU
*   **Sensors:** HC-SR04 Ultrasonic Distance Sensor
*   **User Interface:** Tactile Button Matrix (Pre-set UI optimization)
*   **Display:** 16x2 LCD with I2C module
*   **Actuators:** Piezo Buzzer

 *  I generated this code using AItools
 
 
 #include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

// Buttons
#define BTN_A 2
#define BTN_B 4
#define BTN_C 6
#define BTN_D 8
#define BTN_E 10
#define BTN_F 12
#define BTN_RESET A0

#define BUZZER 11
#define LED 13

// Ultrasonic
#define TRIG A2
#define ECHO A3

// Display control
bool displayActive = false;
bool sensorActive = false;
unsigned long displayStart = 0;

// Timer
unsigned long startTime = 0;
unsigned long setTime = 0;
unsigned long remainingTime = 0;

bool timerRunning = false;
bool buzzerOn = false;

// Buzzer
unsigned long previousBeep = 0;
bool beepState = false;

// Previous states
bool prevA = HIGH, prevB = HIGH, prevC = HIGH;
bool prevD = HIGH, prevE = HIGH, prevF = HIGH;
bool prevReset = HIGH;

// -------- MESSAGES --------
String messages[][2] = {
  {"DRINK 6 L WATER", "DAILY!"},
  {"SLEEP EARLY", "10 PM DAILY"},
  {"WAKE UP EARLY", "MORNING"},
  {"NO JUNK FOOD", "STAY HEALTHY"},
  {"KEEP SILENCE", "ALWAYS"},
  {"KRISHNA SAYS:", "BE PEACEFUL"},
  {"FOCUS ON", "PRESENT"},
  {"NEWTON LAW:", "ACTION=REACTION"},
  {"SHUT UPP!", ":-)"},
  {"FAAAAAAAH...", "LOL"},
  {"SHOCK AYYAVA?", "BROOO"},
  {"I AM CHITTI", "THE ROBOT"},
  {"CHICHUUU...", "ENTAMMA"},
  {"COOKING TIME", "LET'S GO"}
};

int messageIndex = 0;
const int totalMessages = 14;

// -------- DISTANCE --------
long getDistance() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  long duration = pulseIn(ECHO, HIGH, 30000);
  return duration * 0.034 / 2;
}

// -------- BUTTON CHECK --------
bool anyButtonPressed() {
  return (digitalRead(BTN_A)==LOW ||
          digitalRead(BTN_B)==LOW ||
          digitalRead(BTN_C)==LOW ||
          digitalRead(BTN_D)==LOW ||
          digitalRead(BTN_E)==LOW ||
          digitalRead(BTN_F)==LOW ||
          digitalRead(BTN_RESET)==LOW);
}

// -------- SHOW MESSAGE (SEQUENTIAL) --------
void showMessage() {

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print(messages[messageIndex][0]);

  lcd.setCursor(0, 1);
  lcd.print(messages[messageIndex][1]);

  messageIndex++;
  if (messageIndex >= totalMessages) {
    messageIndex = 0;
  }
}

// -------- TIMER DISPLAY --------
void displayCountdown(unsigned long seconds) {
  int mins = seconds / 60;
  int secs = seconds % 60;

  lcd.setCursor(0, 0);
  lcd.print("TIME LEFT:");

  lcd.setCursor(0, 1);

  if (mins < 10) lcd.print("0");
  lcd.print(mins); lcd.print(":");

  if (secs < 10) lcd.print("0");
  lcd.print(secs);

  lcd.print("   ");
}

// -------- START TIMER --------
void activateTimer(int minutes) {
  timerRunning = true;
  buzzerOn = false;

  setTime = minutes * 60000UL;
  startTime = millis();

  lcd.clear();
  lcd.print(minutes);
  lcd.print(" MINUTES");
}

// -------- RESET --------
void resetSystem() {
  timerRunning = false;
  buzzerOn = false;

  noTone(BUZZER);
  digitalWrite(LED, LOW);

  lcd.clear();
  lcd.print("THANK YOU");

  delay(2000);

  lcd.clear();
  lcd.noBacklight();
  displayActive = false;
}

// -------- SETUP --------
void setup() {
  lcd.init();
  lcd.noBacklight();

  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);

  pinMode(BUZZER, OUTPUT);
  pinMode(LED, OUTPUT);

  pinMode(BTN_A, INPUT_PULLUP);
  pinMode(BTN_B, INPUT_PULLUP);
  pinMode(BTN_C, INPUT_PULLUP);
  pinMode(BTN_D, INPUT_PULLUP);
  pinMode(BTN_E, INPUT_PULLUP);
  pinMode(BTN_F, INPUT_PULLUP);
  pinMode(BTN_RESET, INPUT_PULLUP);
}

// -------- LOOP --------
void loop() {

  long distance = getDistance();

  // SENSOR TRIGGER
  if (distance > 5 && distance < 200 && !sensorActive && !timerRunning) {
    sensorActive = true;
    displayActive = true;
    displayStart = millis();

    lcd.backlight();
    showMessage();
  }

  // SENSOR DISPLAY
  if (sensorActive) {

    if (anyButtonPressed()) {
      sensorActive = false;
      lcd.clear();
    }

    else if (millis() - displayStart >= 10000) {
      sensorActive = false;
      lcd.clear();
      lcd.noBacklight();
      displayActive = false;
    }

    else {
      return;
    }
  }

  // BUTTONS
  bool currA = digitalRead(BTN_A);
  bool currB = digitalRead(BTN_B);
  bool currC = digitalRead(BTN_C);
  bool currD = digitalRead(BTN_D);
  bool currE = digitalRead(BTN_E);
  bool currF = digitalRead(BTN_F);
  bool currReset = digitalRead(BTN_RESET);

  if (currA == LOW && prevA == HIGH) { lcd.backlight(); activateTimer(2); }
  if (currB == LOW && prevB == HIGH) { lcd.backlight(); activateTimer(5); }
  if (currC == LOW && prevC == HIGH) { lcd.backlight(); activateTimer(10); }
  if (currD == LOW && prevD == HIGH) { lcd.backlight(); activateTimer(15); }
  if (currE == LOW && prevE == HIGH) { lcd.backlight(); activateTimer(20); }
  if (currF == LOW && prevF == HIGH) { lcd.backlight(); activateTimer(30); }

  if (currReset == LOW && prevReset == HIGH) {
    resetSystem();
  }

  prevA = currA;
  prevB = currB;
  prevC = currC;
  prevD = currD;
  prevE = currE;
  prevF = currF;
  prevReset = currReset;

  // TIMER
  if (timerRunning) {
    unsigned long elapsed = millis() - startTime;

    if (elapsed < setTime) {
      remainingTime = (setTime - elapsed) / 1000;
      displayCountdown(remainingTime);
      digitalWrite(LED, HIGH);
    } else {
      timerRunning = false;
      buzzerOn = true;
      digitalWrite(LED, LOW);
    }
  }

  // BUZZER
  if (buzzerOn) {
    if (millis() - previousBeep >= 500) {
      previousBeep = millis();
      beepState = !beepState;

      if (beepState) tone(BUZZER, 1000);
      else noTone(BUZZER);
    }
  }
}
