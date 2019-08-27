Hatch alırken intake'in üst kısmında bulunan [3M Loop Tape'lerden](https://www.3m.com/3M/en_US/company-us/all-3m-products/~/3M-Loop-Fastener-SJ3571/?N=5002385+3293241225&rt=rud) faydalanıp intake'in üst kısmına yapıştırdığımız [3M Dual Lock bandını ](https://www.3m.com.tr/3M/tr_TR/turkiye-tr/tum-urunler/~/3M-Dual-Lock-Tekrar-Kapat%C4%B1labilen-Bant-SJ3550-250-Siyah-1-in%C3%A7-x-50-yd-0-22-in%C3%A7-5-6-mm-her-kolide-2-adet-Y%C4%B1%C4%9F%C4%B1n/?N=5002385+8709320+8709346+8710676+8710815+8711017+8716423+3294772847&rt=rud) kullandık. Daha sonra yapışan hatchleri rocket ve cargo ship'e asarken ise 1 adet piston kullandık.
```cpp
void hatchStuff();
frc::DoubleSolenoid hatchThrow{6,7}; //PCM channels
```
Yine operasyon için kullandığımız `hatchStuff()` methodunu ve piston kontrolü için `DoubleSolenoid` objesini robot sınıfına dahil ettik.
```cpp
void Robot::hatchStuff()
{
  if(js.GetRawButton(12))
  {
    hatchThrow.Set(frc::DoubleSolenoid::Value::kForward);
  }
  else if(js.GetRawButton(11))
  {
    hatchThrow.Set(frc::DoubleSolenoid::Value::kReverse);
  }
  else
  {
   hatchThrow.Set(frc::DoubleSolenoid::Value::kOff);
  }
}
```
Method joystick butonlarına göre pistonu ileri veya geri hareket ettiriyor. Böylece pistonu ileri pozisyona alıp hatch'i asabiliyoruz. Astıktan sonra ise içeri alıp bir sonraki hedefe hazır hale getiriyoruz.