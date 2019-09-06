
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
Intake sistemini ROCKET ve CARGO SHIP'in belirli seviyelerine taşıyan asansör sistemini çalıştırmak için Victor SPX'e bağlı iki adet RS775 Pro motor kullandık. Ayrıca mekanizmaya bağlı [rotary encoder](https://tr.aliexpress.com/item/32877702646.html?spm=a2g0o.productlist.0.0.12c512d0hAziHG&algo_pvid=d1284184-4e0e-4de5-b24b-20261695ffb5&algo_expid=d1284184-4e0e-4de5-b24b-20261695ffb5-12&btsid=208656bf-7c4a-444f-908a-8f3e05bac848&ws_ab_test=searchweb0_0,searchweb201602_8,searchweb201603_53) aldığımız girdiye bağlı olarak PD kontrol algoritmasını uygulama şansı bulduk. [PID kontrol için daha fazla bilgi.](https://frc-pdr.readthedocs.io/en/latest/control/pid_control.html)

Robot sınıfında motor sürücüler ve encoder objeleri oluşturulduktan sonra PD hesaplamaları için kullandığımız  kütüphanemizden bir obje -`pdc`- ve gerekli hesaplamaları yapmak için `ref`, `baseSpeed`, `kp`, `kd` değişkenleri dahil ettik.

Son olarak ise encoderdan gelen veriyi okumak için `getLiftHeight()`, asansörün hedef yüksekliğini joystickteki 6 butona göre belirlemek için  `setLiftforHatchAndCargo()`, joystickteki iki düğme asansörün hedef yüksekliğini arttıran ve azaltan `manualLiftControl()` methodlarını sınıfın içine yerleştirdik.
```cpp
float Robot::getLiftHeight(){
  float ecRotation = (float)lift_ec.Get()/600; 
  float ilk_katman= ecRotation*(2.0 * 3.14159265 * 1.25);
  return ilk_katman * 3.0 * 1.15;
  /* 3.0=cascade sistemi dolayısıyla son katmanın yüksekliği ilk katmanın 
   üç katı olmalı.
   1.15=ipin düz sarılamamasından dolayı oluşan kaymayı düzeltmek için.
  */
}
```
Kullandığımız encoder 600 pulse değerine sahip olduğu için ilk olarak `ecRotation` değişkenine encoder girdisini 600'e bölerek tam dönüşü aktarıyoruz.

Daha sonra ilk katmanın yüksekliğini hesaplamak için ipi sardığımız makaranın çevresi ile ( `2.0 * 3.14159265 * 1.25`) dönüş sayısını çarpıyoruz.
Son olarak da son katmanı hesaplamak için 3 ile çarpıp ipin hatasından dolayı oluşan kaybı 1.15 değeri ile önlüyoruz.
```cpp
//Robot.cpp
void Robot::manualLiftControl()
{
  if(js.GetRawButton(3))//*up
   ref +=1.25;
  else if(js.GetRawButton(4))//*down
   ref -=0.25;
}
```
Oyun sırasında sürücüler asansörün yüksekliğini belirlediğimiz yükseklikler dışında bir yüksekliğe getirmek isterse bu method sayesinde ayarlama yapabiliyorlar.
```cpp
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
```
Daha önceden belirtildiği üzere asansörü Roket'in belirli hedeflerine otomatik olarak getirmek için joystick'i denetleyen bu fonksiyonu kullandık.
```cpp
  //Robot.cpp
  void Robot::AutonomousInit() {
  baseSpeed = 0; //!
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
Oyun öncesi çalışan `AutonomousInit()` methodunda motor sürücülere verilecek hızı tutan `basespeed` değişkenini 0'a ayarladık. Sonrasında PD hesaplamasında kullanılacak kP ve kD değerlerini ilgili değişkenlere verdik. Bu değerleri bulurken [Ziegler-Nichols](https://en.wikipedia.org/wiki/Ziegler%E2%80%93Nichols_method) yönteminden faydalandık.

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
