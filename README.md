# Smart-Blind-Stick-For-Visually-Impaired-People
This project helps visually impaired people detect obstacles while walking. it uses an ultrasonic sensor to detect objects and a buzzer to alert the user
code 
#define trigPin 9
#define echoPin 10
#define buzzer 6
#define led 7

long duration;
int distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzer, OUTPUT);
  pinMode(led, OUTPUT);

  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH, 30000);

  distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance > 0 && distance <= 50) {
    digitalWrite(buzzer, HIGH);
    digitalWrite(led, HIGH);
  }
  else {
    digitalWrite(buzzer, LOW);
    digitalWrite(led, LOW);
  }

  delay(100);
}
working principle
-Ultrasonic sensor sends ultrasonic waves.
-Waves hit an obstacle and return to the sensor.
-Arduino calculates the distance.
-If an obstacle is within 50 cm, the buzzer sounds and LED glows.
-If no nearby obstacle is detected, the buzzer remains OFF

expected output
Obstacle distance alert
100cm  --- No Alert
50cm   --- Buzzer ON
20cm   --- Buzzer ON

Future improvements
-Water detection sensor.
-Voice announcement using DFPlayer Mini.
-GPS location tracking.
-Rechargeable battery.
-Vibration motor for silent alerts.
