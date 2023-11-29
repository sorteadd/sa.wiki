 ````c++
const int sensorPin = A0; // 조도 센서 연결 핀
int sensorValue; // 조도 센서 값 저장 변수

void setup() {
  Serial.begin(9600); // 시리얼 통신 시작
}

void loop() {
  sensorValue = analogRead(sensorPin); // 조도 센서에서 값 읽기
  Serial.println(sensorValue); // 값 시리얼로 출력
  delay(500); // 0.5초 딜레이
}````




````java
import processing.serial.*;

Serial myPort; // 시리얼 통신을 위한 객체
int backgroundColor = 0; // 초기 배경 색상 설정 (검은색)

void setup() {
  size(400, 400);
  myPort = new Serial(this, "COMx", 9600); // COMx에 해당하는 포트 번호로 변경
}

void draw() {
  if (myPort.available() > 0) {
    int sensorValue = Integer.parseInt(myPort.readStringUntil('\n').trim());
    
    // 센서 값에 따라 배경 색상 변경
    if (sensorValue > 500) {
      backgroundColor = color(255, 0, 0); // 빨간색
    } else {
      backgroundColor = color(0, 0, 255); // 파란색
    }
  }
  
  background(backgroundColor); // 배경 색상 적용
}````
````java
else if (m.indexOf("GET")==0) {

      c.write("HTTP/1.1 200 OK\r\n"); // POST 규격

      c.write("Content-length: " + msg.length() + " \r\n\r\n"); // 데이터 길이

      c.write(msg);
````

​


