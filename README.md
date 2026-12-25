# Smart-Automatic-Street-Light
An Arduino Uno-based smart street light system that automatically turns ON in darkness and OFF in daylight using an IDR sensor.
code:
int ldr = A0;
int led1 = 8;
int led2 = 9;
int led3 = 10;

int value;

void setup() {
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
  pinMode(led3, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  value = analogRead(ldr);
  Serial.println(value);

  if (value < 500) {
    digitalWrite(led1, HIGH);
    digitalWrite(led2, HIGH);
    digitalWrite(led3, HIGH);
  }
  else {
    digitalWrite(led1, LOW);
    digitalWrite(led2, LOW);
    digitalWrite(led3, LOW);
  }

  delay(500);
}
 Working Process
1. The LDR sensor detects surrounding light.
2. Arduino reads the LDR value.
3. During darkness, LEDs automatically turn ON.
4. During daylight, LEDs automatically turn OFF.
5. This reduces unnecessary electricity consumption.
 Applications
- Smart city street lighting
- Highway lighting
- Parking areas
- Garden lighting
- Automatic outdoor lighting
<img width="959" height="719" alt="saved-image-file_000000006db492089bd8970cce1151de" src="https://github.com/user-attachments/assets/d7beaf78-8ee6-4e77-b1e1-8a71b6e54dab" />
