Welcome to the KelRot-5655-Deep-Space-Code wiki!
## Sürüş sistemi

FRC oyunlarında hiç değişmeyen bir şey var ise bu da robotların saha düzleminde hareket etmeleridir. Bu hareketi sağlamak için [Kit of Parts](https://www.firstinspires.org/robotics/frc/kit-of-parts) kapsamında olan [AM14U4](https://www.andymark.com/products/am14u4-kit-of-parts-chassis?via=Z2lkOi8vYW5keW1hcmsvV29ya2FyZWE6OkNhdGFsb2c6OkNhdGVnb3J5LzVhZjhkN2Y1YmM2ZjZkNWUzNmYyMzRkOA) kodlu drive base'i kullandık. 
 Yani Differential Drive sınıfına giren bir sürüş sistemine sahip olduk. [Sürüş sistemleri](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/914814-wpilib-drive-classes-drivetrain-types) ile ilgili detaylı bilgiyi linkte bulabilirsiniz. 

```cpp
  //Robot.h
  frc::Joystick drive_js{0};

  frc::Talon m_frontRight{2}; //PWM
  frc::Talon m_rearRight{3};
  frc::Talon m_frontLeft{4};
  frc::Talon m_rearLeft{4};
  
  frc::SpeedControllerGroup driveMotors_right{m_frontRight,m_rearRight}; 
  frc::SpeedControllerGroup driveMotors_left{m_frontLeft,m_rearLeft};
  frc::DifferentialDrive rd{driveMotors_left,driveMotors_right};
```
Kodu yazarken de buna uygun olarak `DifferentialDrive`  sınıfını kullandık. Sınıfın kullanımı için [burayı](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/914148-driving-a-robot-using-differential-drive) ziyaret edebilirsiniz. Daha da detaylı açıklama için [WPIlib dokümentasyonunun ilgili sayfasına](https://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1DifferentialDrive.html) bakılabilir.

Motor sürücü olarak Talon SR tercih ettik. Robot ani frenlerde devrilebileceği için [coast](https://firstwiki.github.io/wiki/talon-sr#coastbrake) modunu ayarladık. 
```cpp
 //Robot.cpp > Robot::Periodic()
 rd.CurvatureDrive(drive_js.GetRawAxis(1), drive_js.GetRawAxis(4)*0.75 ,drive_js.GetRawAxis(7)); 
```
Yukarıdaki linklerde anlatıldığı üzere sürüş methodunun alternatifleri arasından [CurvatureDrive](https://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1DifferentialDrive.html#a7f6af2233e75b79f70faaac79c929e87)'ı seçtik.  Kullanımı linkte olan bu methodu seçmemizde yüksek hızlardaki kontrol kolaylığı ve quick turn butonu ile keskin dönüşler yapabilmesi öne çıktı.

Ayrıca methoda girilen parametreler görüldüğü üzere kumandadan `Joystick` sınıfı kullanılarak veriliyor. Joystick kullanımı ile ilgili aşağıdaki linklerden faydalanılabilir.
[Driver Station hakkında](https://wpilib.screenstepslive.com/s/currentCS/m/24192?data-resolve-url=true&data-manual-id=24192) \
[Drive Station girdileri](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241880-driver-station-input-overview) \
[Joystickler](https://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241881-joysticks)

Eğer Victor SPX veya Talon SRX ile yukarıdaki sınıfları kullanmak isterseniz hatayla karşılaşabilirsiniz. Bunun sebebi sonradan eklenen bu motor sürücü sınıflarının WPIlib'de var olan `SpeedController` sınıfından miras almamasıdır. Bu durumu çözmek için PWM'li motor sürücüler yukarıdaki gibi tanımlanıp methoda verilip, sonrasında bu motorun sürücülerin PWM sinyali drive motorlarına verilebilir. Örnek:

```cpp
  //class Robot:
  frc::Spark drive_r; 
  frc::Spark drive_l; 

  VictorSPX frontRight{1};//CAN
  VictorSPX rearRight{2};
  VictorSPX frontLeft{3};
  VictorSPX rearLeft{4};

  frc::DifferentialDrive rd{drive_r,drive_l};
```

```cpp
  //Robot::TeleopPeriodic() veya Robot::AutonomousPeriodic() :
  rd.CurvatureDrive(drive_js.GetRawAxis(1),drive_js.GetRawAxis(4)*0.75,drive_js.GetRawButton(7));
  
  frontRight.Set(ctre::phoenix::motorcontrol::ControlMode::PercentOutput,drive_r.Get());
  rearRight.Follow(m_frontRight);
  frontLeft.Set(ctre::phoenix::motorcontrol::ControlMode::PercentOutput,drive_l.Get());
  rearLeft.Follow(m_frontLeft);

```