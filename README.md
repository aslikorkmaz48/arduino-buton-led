# Arduino Buton-LED Kontrol Projesi

Arduino ile butona basıldığında LED’in yanmasını sağlayan basit bir devredir.  
Tinkercad platformunda simüle edilmiştir.

## Kullanılan Malzemeler
- Arduino UNO  
- LED  
- Buton  
- 220 ohm direnç  
- Tinkercad

## Kod

```cpp
int led = 9;
int button = 4;

void setup() {
  pinMode(led, OUTPUT);
  pinMode(button, INPUT);
}

void loop() {
  if (digitalRead(button) == HIGH)
    digitalWrite(led, HIGH);
  else
    digitalWrite(led, LOW);
}
Tinkercad Linki
Tinkercad Devresi

Geliştirici
Aslı Korkmaz
📧 korkmaz.asli2003@gmail.com

Teşekkür ve Saygılar
Projede emeği geçen herkese teşekkür eder, saygılarımı sunarım.
Tinkercad ve Arduino topluluğuna minnettarım.
