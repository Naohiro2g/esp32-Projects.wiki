```
/*
  Blink
  sample code for esp32 dev board
 */

int led = 2;

// the setup routine runs once when you press reset:
void setup() {
  // initialize the digital pin as an output.
  pinMode(led, OUTPUT);
}

// the loop routine runs over and over again forever:
int t = 50;
void loop() {
  for (int t = 50; t < 250; t += 10) {
    digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
    delay(t * 1);               // wait
    digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
    delay(t * 1);               // wait
    digitalWrite(led, HIGH);
    delay(t * 1);
    digitalWrite(led, LOW);
    delay(t * 1);
    digitalWrite(led, HIGH);
    delay(t * 3);
    digitalWrite(led, LOW);
    delay(t * 1);
  }
}
```