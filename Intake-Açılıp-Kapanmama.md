Oyun manuelinde belirtildiği üzere robotlar maça başlamadan önce herhangi bir parçası frame perimeter dışında kalamaz. Ancak intake sisteminin ise çalışma mantığı gereği dışarıda olması gerekiyordu. Buna çözüm olarak iki adet piston maç başlamadan önce intake'i içeride tutuyor ve maç başladıktan sonra sürücü kontrolü ile açılıyor. 

```cpp
//Robot.h
void extension();
frc::DoubleSolenoid intakeLowering{2,3}; //PCM channels
```
İki pistonu kontrol etmek için PCM'e bağlı bir adet [Double Solenoid](https://www.andymark.com/products/double-solenoid-valve-mead-1-8-npt) yeterli oldu. Robot sınıfının içinde operasyonu gerçekleştirmek için bir de `extension()` methodunu ekledik.
```cpp
//Robot.cpp
void Robot::extension(){
  if(js.GetRawButton(1)){
    intakeLowering.Set(frc::DoubleSolenoid::Value::kReverse);
  }
  else if(js.GetRawButton(2)){
    intakeLowering.Set(frc::DoubleSolenoid::Value::kForward);
  }
  else{
    intakeLowering.Set(frc::DoubleSolenoid::kOff);
  }
}
```
Method Joystick inputlarını denetleyip `DoubleSolenoid` sınıfının methodları ile pistonları kontrol ediyor. Pnömatik sistemleri ve kod kullanımları ile ilgili aşağıdaki linklerden bilgi alabilirsiniz.

[Pnömatik manueli-pdf](https://firstfrc.blob.core.windows.net/frc2017/pneumatics-manual.pdf) \
[Kompresör sınıfı ile ilgili bilgi](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241865-operating-a-compressor-for-pneumatics) \
[Solenoid sınıfları ile ilgili bilgi](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241866-operating-pneumatic-cylinders-solenoids) \
[DoubleSolenoid için dokümentaston](https://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1DoubleSolenoid.html)
- ## Intake Cargo Alma ve Atma Sistemi
[robot fotoğrafı hoş olur]
Kargo alma sistemi için 2 adet [RS775Pro](http://www.wcproducts.net/217-4347) ve onların çevirdiği sağda ve solda üçer tane toplam 6 adet [compilant wheel](https://www.andymark.com/products/4-in-compliant-wheel-8mm-bore-35a-durometer?via=Z2lkOi8vYW5keW1hcmsvV29ya2FyZWE6Ok5hdmlnYXRpb246OlNlYXJjaFJlc3VsdHMvJTdCJTIyYnV0dG9uJTIyJTNBJTIyc2VhcmNoJTIyJTJDJTIycSUyMiUzQSUyMmNvbXBsaWFudCt3aGVlbCUyMiUyQyUyMnV0ZjglMjIlM0ElMjIlRTIlOUMlOTMlMjIlN0Q) kullandık. 
```cpp
  //Robot.h
  void intake();
  
  frc::VictorSP leftIntake{0};//PWM
  frc::VictorSP rightIntake{1};
```
Motorları iki adet VictorSP kontrol ediyor. İşlemi gerçekleştirmek için `intake()` methodunu Robot sınıfına dahil ettik.
```cpp
  //Robot.cpp
  void Robot::intake()
  {
    if(js.GetPOV()==180)
    {
      rightIntake.Set(-1.0);
      leftIntake.Set(1.0);
    }
    else if(js.GetPOV()==0)
    {
      rightIntake.Set(1.0);
      leftIntake.Set(-1.0);
    } 
    else
    {
      rightIntake.Set(0.0);
      leftIntake.Set(0.0);
    } 
  }
```
Method 2 adet Joystick butonundan gelen inputları kontrol ediyor ve butona göre motorları dışa veya içe doğru çeviriyor. Bu şekilde cargo alıp atabiliyor. Bunları yaparken Victor motor sürücü sınıfının `Set()` methodunu kullanarak PWM sinyalleri ile motor sürücü ile haberleşiliyor. Motor sürücülerin kontrolü için aşağıdaki linklerden yararlanabilirsiniz. 

[PWM kullanan motor sürücüleri ile motor sürme hakkında bilgi](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241859-driving-motors-with-pwm-speed-controller-objects) \
[Motor sürücülerin dokümentasyonu (örnek olarak VictorSP)](https://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1VictorSP.html)