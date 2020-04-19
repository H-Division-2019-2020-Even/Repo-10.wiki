
const int buzzer =15; //buzzer pin at 15

void setup() {

  // put your setup code here, to run once:

  pinMode(5,OUTPUT);//green LED

  pinMode(6,INPUT);//Ir sensor inside the container

  pinMode(7,OUTPUT);//red LED

  pinMode(8,INPUT);//Ir sensor for sensing plate

  pinMode(9,OUTPUT);//DC motor for 1st belt

  pinMode(10,OUTPUT);

  pinMode(11,OUTPUT);//dc motor for 2nd conveyor belt

  pinMode(12,OUTPUT);

  pinMode(13,OUTPUT);//dc motor for rack and pinion

  pinMode(14,OUTPUT);

  pinMode(buzzer,OUTPUT);//pin for buzzer

  Serial.begin(9600);

}

void loop() {

  // put your main code here, to run repeatedly:

  char val=Serial.read();

  int ir1=digitalRead(6);//ir sensor inside the container

  int ir2=digitalRead(8);//ir sensor for sensing plate

  Serial.println(ir1);

  Serial.println(ir2);

  if(val=='a')  //The bot is switched on

  {

    digitalWrite(5,HIGH); //Green LED glows

  }

  if(ir1==1) //No roti in container

  {

    digitalWrite(7,HIGH);//Red led blinks for 8 seconds

    delay(8000);

    digitalWrite(7,LOW);

  }

  else if(ir1==0)//roti holder contains roti

  {

    if(ir2==1)//indicates there is no plate

    {

      digitalWrite(7,HIGH);//Red led is on

    }

    else

    {

      if(val=='p'||val=='b') //p-plain roti b-butter roti

      {

        digitalWrite(11,HIGH);//2nd conveyor belt starts moving

        digitalWrite(12,LOW);

        digitalWrite(9,HIGH);//dc on for 1st conveyor belt

        digitalWrite(10,LOW);

        delay(5000);

        digitalWrite(9,LOW);//dc motor off for 1st conveyor

        digitalWrite(10,LOW);

        digitalWrite(11,LOW);//dc motor off 2nd conveyor

        digitalWrite(12,LOW);

      }

      if(val=='b')//if it is butter roti

      {

        digitalWrite(11,HIGH);//2nd conveyor belt starts moving

        digitalWrite(12,LOW);

        digitalWrite(13,HIGH);//dc motor on for rack and pinion in clockwise direction

        digitalWrite(14,LOW);

        delay(3000);

        digitalWrite(13,LOW);//after delay of 3 secs in anti clockwise direction

        digitalWrite(14,HIGH);

        delay(3000);

        digitalWrite(13,LOW);//dc motor off after 6 secs

        digitalWrite(14,LOW);

        delay(4000);

        digitalWrite(11,LOW);//after 4 secs of butter application conveyor belt turns off

        digitalWrite(12,LOW);

        tone(buzzer,1000);//for 1kH signal

        delay(3000);

        noTone(buzzer);//indicates process completion
        
        
      }
      else if(val=='p')//if plain roti
      {
        digitalWrite(11,HIGH);//2nd conveyor belt starts moving
        digitalWrite(12,LOW);
        delay(10000);
        digitalWrite(11,LOW);//2nd conveyor belt turns off
        digitalWrite(12,LOW);
        tone(buzzer,1000);//for 1kH signal
        delay(3000);
        noTone(buzzer);//indicates process completion
      }
      
    }
  }
  

}

