# Elektronik sistem
[FRC elektroniğine](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/599672-frc-control-system-hardware-overview) ve  [nasıl bağlanacağına](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/599673-wiring-the-frc-control-system) linklerden ulaşabilirsiniz. Ayrıca  [takım 3128](http://team3128.org/) tarafından hazırlanan elektronik FRC Control System Layout'a da [buradan](https://www.chiefdelphi.com/t/pic-upgraded-frc-control-system-wiring-diagram/1665280) ulaşabilirsiniz.

FRC standartlarına uygun olarak hazırladığımız robot elektroniğinde tercihe bağlı olan bölümlerden bahsedecek olursak; 

RoboRIO'ya CAN aracılığı ile bağlı: \
Asansör motorlarının kontrolü için 2 adet [Victor SPX](http://www.ctr-electronics.com/victor-spx.html)  

RoboRIO'ya PWM aracılığı ile bağlı: \
Sürüş motorlarının kontrolü için 4 adet Talon SR [Talon SR](http://www.andymark.com/Talon-p/am-talon-discontinued.html), \
Intake'in cargo almasına yarayan motorlar için 2 adet [Victor SP](https://www.ctr-electronics.com/downloads/pdf/Victor-SP-Quick-Start-Guide.pdf)

roboRIO'ya Digital I/O portlarında bağlanan sensörler:\
Sürüş kontrolü için gearboxlara yerleştirilen 2 adet [SRX Magnetic Encoder](http://www.ctr-electronics.com/srx-magnetic-encoder.html)

PCM'e bağlı: \
Hatch yapıştırmak için pistonu kontrol eden 1 adet [Double Solenoid](https://www.andymark.com/products/double-solenoid-valve-mead-1-8-npt) \
Intake'i aşağıda tutmak için 2 pistonu kontrol eden 1 adet [Double Solenoid](https://www.andymark.com/products/double-solenoid-valve-mead-1-8-npt) 

Robottaki CAN yolu PDB-RoboRIO-Victor SPX'ler-PCM şeklinde bağlanmıştır. PCM ve PDB ile roboRIO iletişimi kütüphanelerde varsayılan olarak [CAN bus](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/599694-using-the-can-subsystem-with-the-roborio) aracılığı ile sağlandığından kod kullanımında herhangi bir sıkıntı yaşanmamaktadır. Ancak iş CAN bus ile bağlanan Victor SPX ve Talon SRX gibi motor sürücülerine geldiğinde WPIlib kütüphanesindeki [SpeedController](https://first.wpi.edu/FRC/roborio/release/docs/cpp/classfrc_1_1SpeedController.html#details) sınıfının PWM ile sinyal vermeyi desteklediğini görüyoruz. CAN bus ile bağlanan bu motor sürücüleri kontrol etmek için [Cross The Road Electronics](http://www.ctr-electronics.com/)'in kütüphanelerini robot kodu projesine aktarımını sağlamak ve yine aynı firmaya ait Phoenix yazılımı ile CAN aygıtlarının kurulumunu yapmak gerekti.

Kurulum için faydalı linkler: \
[Phoenix dokümentasyonu ana sayfası](https://phoenix-documentation.readthedocs.io/en/latest/) \
[Motor sürücü testleri ve ince ayarları](https://phoenix-documentation.readthedocs.io/en/latest/ch13_MC.html) \
[Phoenix hakkında temel bilgiler](https://phoenix-documentation.readthedocs.io/en/latest/ch03_PrimerPhoenixSoft.html) \
[Phoenix'in kurulumu](https://phoenix-documentation.readthedocs.io/en/latest/ch05_PrepWorkstation.html) \
[roboRIO'yu hazırlama](https://phoenix-documentation.readthedocs.io/en/latest/ch06_PrepRobot.html) \
[CAN Bus'ı kurma ve Phoenix ile kurulumu tamamlama](https://phoenix-documentation.readthedocs.io/en/latest/ch08_BringUpCAN.html) \
[Kütüphaneleri projeye ekleme](https://phoenix-documentation.readthedocs.io/en/latest/ch05a_CppJava.html) 

Kurulumu yaparken biz bu linklerden yararlandık. Daha detaylı bilgiyi dokümentasyonun içinde bulabilirsiniz.
 
 Ek olarak PWM ve CAN hakkında bilgi almak için [buradan](https://alex-spataru.gitbooks.io/frc-robot-programming/content/Book/Chapters/1.3.html) hala hazırlanmakta olan bir FRC Programlama rehberinin ilgili bölümünü inceleyebilirsiniz.