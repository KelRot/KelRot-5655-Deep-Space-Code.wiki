
https://frc-pdr.readthedocs.io/en/latest/index.html
```cpp
//Robot.h
VictorSPX frontLift{0};//CAN 
VictorSPX rearLift{1};

frc::Encoder lift_ec{0,1}; // DI/O

PDController pdc;
int ref;
double baseSpeed;
float kp,kd;

float getLiftHeight();
void setLiftforHatchAndCargo();
void manualLiftControl();
```
```cpp
//Robot.cpp
void Robot::manualLiftControl()
{
  if(js.GetRawButton(3))//*up
   ref +=1.25;
  else if(js.GetRawButton(4))//*down
   ref -=0.25;
}

void Robot::setLiftforHatchAndCargo()
{
  if(drive_js.GetRawButtonPressed(5)){//*ground level
    ref = 0;
  }
  else if(js.GetRawButtonPressed(5)){//*Cargo level 3
    ref=220;
  }
  else if(js.GetRawButtonPressed(6)){//*Cargo level 2
    ref=150;
  }
  else if(js.GetRawButtonPressed(7)){//*Cargo level 1
    ref=80;
  }
  else if(js.GetRawButtonPressed(8)){//*Hatch level 3
    ref=188;
  }
  else if(js.GetRawButtonPressed(9)){//*Hatch level 2
    ref=118;
  }
  else if(js.GetRawButtonPressed(10)){//*Hatch level 1
    ref=32;
  }
}

float Robot::getLiftHeight(){
  float ecRotation = (float)lift_ec.Get()/600; 
  float ilk_katman= ecRotation* 2.0 * 3.14159265 * 1.25;
  return ilk_katman * 3.0 * 1.15;
  /* 3.0=cascade sistemi dolayısıyla son katmanın yüksekliği ilk katmanın 
   üç katı olmalı.
   1.15=ipin düz sarılmamasından dolayı oluşan kaymayı düzeltmek için.
  */
}
```
```cpp
  //Robot.cpp
  void Robot::AutonomousInit() {
  baseSpeed = 1;
  kp=0.008;
  kd=0.075;
  pdc.setkP(kp);
  pdc.setkD(kd);
  ref = 0;

  frontLift.Set(ControlMode::PercentOutput,0);
  rearLift.Set(ControlMode::PercentOutput,0);
  lift_ec.Reset();
  
  //runPControl = false;
}
```
```cpp
  //Robot.cpp > Robot::Periodic
  manualLiftControl();
  setLiftforHatchAndCargo();

  float error = ref-getLiftHeight();
  pdc.setError(error);
  float output = pdc.getOutput();
  baseSpeed += output;
  if(baseSpeed >= 1){
    baseSpeed = 1;
  }
  if(baseSpeed<-1){
    baseSpeed = -1;
  } 
  double speed = baseSpeed;
  frontLift.Set(ControlMode::PercentOutput,speed);
  rearLift.Set(ControlMode::PercentOutput,speed);

  std::cout<<"lift height="<<getLiftHeight()<<std::endl;
  std::cout<<"error="<<error<<std::endl;
```
PD kontrol,tuning vs PD kontrol için ayrı repo?
