Welcome to the Sign-Language-Cognition wiki!




### **1)Motivation**
 Developed for better communication between ordinary people who are not learning sign language and hearing-impaired people It is not a perfect sentence, but it can communicate much better by translating a certain amount of words*


**### 2)API description**
 intel 5300 csi, and hydropon gloves made using Arduino. After transmitting the data, the sign language is translated and the user is informed by voice

### **3)installation Environment**
## *Arduino motion
    —PYTHON 
    -ARDUINO
## *WI-FI motion		
    -Ubuntu 14.04.4
    -Matlab (install signal processing toolbox)
    -C
    -Python(version 3.6.5)


**### 4)Example Code <Arduino>**
#include <SoftwareSerial.h>

  int bufferPosition;
  const int flexPin5= A4; 
  const int flexPin4 = A3;
  const int flexPin3 = A2;
  const int flexPin1 = A0;
  const int flexPin2 = A1;

void setup(){
  Serial.begin(9600); 
}
void loop(){
  int flexVal1 = analogRead(flexPin1);
  int flexVal2 = analogRead(flexPin2);
  int flexVal3 = analogRead(flexPin3);
  int flexVal4 = analogRead(flexPin4);
  int flexVal5 = analogRead(flexPin5);
    int f1=500,f2=500,f3=500,f4=500,f5=500;

  if(abs(flexVal1-f1)>100 || abs(flexVal2-f2)>100 ||abs(flexVal3-f3)>100 || abs(flexVal4-f4)>100 || abs(flexVal5-f5)>100){
  Serial.print(flexVal1);
  Serial.print(",");
  Serial.print(flexVal2);
  Serial.print(",");
  Serial.print(flexVal3);
  Serial.print(",");
  Serial.print(flexVal4);
  Serial.print(",");
  Serial.print(flexVal5);
  Serial.print("\n");
  }    
  delay(1000);
  
}


**### 5)result**





