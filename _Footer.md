``#include<Servo.h>
Servo servo2; //SERVO motor at rear

int servo_pos2=30;//initial position of servo is 30 degrees since it must rotate in opposite orientation of Servo1

void setup() 
{
  servo2.attach(10);//Input given to the digital pin 10 
}
void loop() 
{
  //rotation of servo from 30 to 0 degree 
  for(servo_pos2=30;servo_pos2>0;servo_pos2--)
  {
    servo2.write(servo_pos2);  
  }
  delay(1000);
  //rotation of servo from 0 to 30 degree 
  for(servo_pos2=0;servo_pos2<30;servo_pos2++)
  {
    servo2.write(servo_pos2);
  }
  delay(1000);
}