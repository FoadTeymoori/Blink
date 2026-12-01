<div align="center">

# 💡 Blink

*Blinking an LED with Arduino using three different algorithms*

[![C++](https://img.shields.io/badge/C%2B%2B-100%25-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://github.com/FoadTeymoori/Blink)

</div>


```cpp
// Algorithm 1: Using the Arduino built-in LED

void setup() {

  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);

  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}


// Algorithm 2: Using pin 13

void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(1000);

  digitalWrite(13, LOW);
  delay(1000);
}


// Algorithm 3: Using pin 2
int LED = 2;


void setup() {
  pinMode(LED, OUTPUT);
}

void loop() {
  digitalWrite(LED, HIGH);
  delay(1000);

  digitalWrite(LED, LOW);
  delay(1000);
}

```
