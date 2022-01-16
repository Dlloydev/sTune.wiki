## Inflection Point Step Tests

### Hardware

|                            Board                             |                            Sensor                            |                            Heater                            |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![image](https://user-images.githubusercontent.com/63488701/148284811-44dfea0b-3946-45e7-aab8-04d73a99737c.png)[TCLab (Arduino Leonardo)](http://apmonitor.com/pdc/index.php/Main/ArduinoTemperatureControl) | ![image](https://user-images.githubusercontent.com/63488701/148284389-f9b7d6ba-b14f-490f-a008-04fb329dee6e.png)[TMP36GZ Thermistor](https://apmonitor.com/pdc/index.php/Main/TCLabSensor) | ![image](https://user-images.githubusercontent.com/63488701/148286496-f03fb73f-30fa-4242-a93d-ad23830bf672.png)[TIP31C](https://apmonitor.com/pdc/index.php/Main/TCLabActuator) |

- From the TCLab's [benchmark](https://raw.githubusercontent.com/APMonitor/arduino/master/CACE_2020_Preprint.pdf), the time constant (τ ) of this hardware setup is 2.9 min (174 sec).

### Autotune

- [Autotune Digital Output](https://github.com/Dlloydev/sTune/wiki/Autotune_PID_Digital_Out_Reference)   ![image](https://user-images.githubusercontent.com/63488701/149647496-f4459516-a483-469e-af1e-90a54fbd909e.png)  (for relay, MOSFET or transistor PID control)
