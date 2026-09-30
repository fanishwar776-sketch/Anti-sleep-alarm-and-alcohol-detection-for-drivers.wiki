Welcome to the Anti-sleep-alarm-and-alcohol-detection-for-drivers wiki!
<img width="2816" height="1536" alt="Image_ekzzgwekzzgwekzz" src="https://github.com/user-attachments/assets/95bbe0a6-3a85-410b-8806-99510d94a806" />

Hardware Requirements Microcontroller: Arduino Uno
Gas Sensor: MQ-3 Alcohol Sensor module   
Tilt/Proximity Sensor: IR Proximity Sensor to detect when the driver's head tilts down   
Alarm: Piezo Buzzer   Indicators:1x Red LED (Alcohol detection warning)  
 1x Yellow LED (Anti-sleep warning)   1x Green LED (Active power indicator)   
Resistors: 4x 220Ω resistors (for the LEDs and buzzer)   
Power Supply: 9V Battery   
Miscellaneous: A push button (for the reset circuit), a breadboard, and jumper wires.  

CODE:-
// --- Pin Definitions ---
const int mq3Pin = A0;         // MQ-3 Alcohol Sensor connected to Analog Pin A0
const int irSensorPin = 2;     // IR Proximity Sensor connected to Digital Pin 2
const int yellowLedPin = 7;    // Anti-Sleep Indicator LED (Yellow) connected to D7
const int redLedPin = 8;       // Alcohol Indicator LED (Red) connected to D8
const int buzzerPin = 9;       // Piezo Buzzer connected to D9

// --- Calibration ---
// Adjust this threshold based on testing in your environment (range: 0 - 1023)
const int alcoholThreshold = 400; 

void setup() {
  // Initialize serial communication for debugging
  Serial.begin(9600);

  // Set pin modes
  pinMode(irSensorPin, INPUT);
  pinMode(yellowLedPin, OUTPUT);
  pinMode(redLedPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);

  // Set initial state (Turn off all warnings)
  digitalWrite(yellowLedPin, LOW);
  digitalWrite(redLedPin, LOW);
  digitalWrite(buzzerPin, LOW);
}

void loop() {
  // Read sensor values
  int alcoholLevel = analogRead(mq3Pin);
  int sleepState = digitalRead(irSensorPin);

  // Print values to Serial Monitor for testing and calibration
  Serial.print("Alcohol Level: ");
  Serial.print(alcoholLevel);
  Serial.print(" | IR Sensor State: ");
  Serial.println(sleepState);

  bool alarmTriggered = false;

  // --- 1. Alcohol Detection Logic ---
  if (alcoholLevel > alcoholThreshold) {
    digitalWrite(redLedPin, HIGH); // Turn on Red LED
    alarmTriggered = true;
  } else {
    digitalWrite(redLedPin, LOW);  // Turn off Red LED
  }

  // --- 2. Anti-Sleep (Head Tilt) Logic ---
  // Note: Most IR proximity sensors (like E18-D80NK) output LOW when an object is detected.
  // If your sensor works inversely (HIGH when sleep is detected), change "LOW" to "HIGH" below.
  if (sleepState == LOW) {
    digitalWrite(yellowLedPin, HIGH); // Turn on Yellow LED
    alarmTriggered = true;
  } else {
    digitalWrite(yellowLedPin, LOW);  // Turn off Yellow LED
  }

  // --- 3. Master Alarm Control ---
  if (alarmTriggered) {
    digitalWrite(buzzerPin, HIGH); // Sound the buzzer if either condition is met
  } else {
    digitalWrite(buzzerPin, LOW);  // Silence the buzzer if safe
  }

  // Small delay for system stability
  delay(200);
}