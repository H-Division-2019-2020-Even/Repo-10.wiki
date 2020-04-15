Program for sprint 1:

void setup() {
  // put your setup code here, to run once:
  pinMode(11,OUTPUT);//DC motor for 2nd conveyor
  pinMode(12,OUTPUT);//DC motor for 2nd conveyor
  pinMode(10,OUTPUT);//GREEN LED
  pinMode(8,OUTPUT);//DC motor for 1st conveyor
  pinMode(9,OUTPUT);//DC motor for 1st conveyor
  pinMode(13,INPUT);//Ir sensor inside the container
  pinMode(14,OUTPUT);//red LED
  Serial.begin(9600);

}

void loop() {
  // put your main code here, to run repeatedly:
  int ir=digitalRead(13);
  Serial.println(ir);
  char val=Serial.read();
  if(ir==1)
  {
    digitalWrite(14,HIGH);//Red LED glows indicating roti holder is empty
  }
  else
  {
    //Roti is moved out of container and conveyor starts moving
  if(val=='1')
  {
    digitalWrite(10,HIGH);//green LED glows when bot is turned on
    digitalWrite(11,HIGH);//2nd conveyor belt starts moving
    digitalWrite(12,LOW);
    /*delay(10000);
    digitalWrite(11,HIGH);
    digitalWrite(12,HIGH);*/
  }
  if(val=='0')
  {
    digitalWrite(8,HIGH);//1st conveyor belt moves for 5 seconds and then stops
    digitalWrite(9,LOW);
    delay(5000);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);

  }
  }
    
  
  

}