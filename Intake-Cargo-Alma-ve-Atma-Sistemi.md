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