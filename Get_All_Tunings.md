This example was run using the [TCLab](http://apmonitor.com/pdc/index.php/Main/ArduinoTemperatureControl) Arduino shield that connects to an Arduino Leonardo board.

### Hardware

|                            Board                             |                            Sensor                            |                            Heater                            |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![image](https://user-images.githubusercontent.com/63488701/148284811-44dfea0b-3946-45e7-aab8-04d73a99737c.png)[TCLab (Arduino Leonardo)](http://apmonitor.com/pdc/index.php/Main/ArduinoTemperatureControl) | ![image](https://user-images.githubusercontent.com/63488701/148284389-f9b7d6ba-b14f-490f-a008-04fb329dee6e.png)[TMP36GZ Thermistor](https://apmonitor.com/pdc/index.php/Main/TCLabSensor) | ![image](https://user-images.githubusercontent.com/63488701/148286496-f03fb73f-30fa-4242-a93d-ad23830bf672.png)[TIP31C](https://apmonitor.com/pdc/index.php/Main/TCLabActuator) |

### Details

- From the TCLab's [benchmark](https://raw.githubusercontent.com/APMonitor/arduino/master/CACE_2020_Preprint.pdf), the dominant time constant (τ ) is 2.9 min or **174 sec**. 
- Tested using Arduino 1.8.15 and sTune 2.1.0 on Windows10.
- This test runs a `directIP` test with a small step output of 25 (9.8%), then prints the test run with the `printALL` setting. When the test completes, the sketch prints the tuning parameters (Kp, Ki, Kd) for every available tuning rule.

### Test Code

```c++
#include <sTune.h>

// pins
const uint8_t inputPin = 0;
const uint8_t outputPin = 3;

// test setup
uint32_t testTimeSec = 300;
const uint16_t samples = 500;
uint32_t settleTimeSec = 10;
const float inputSpan = 80;
const float outputSpan = 255;
float outputStart = 0;
float outputStep = 25;

// temperature
const float mvResolution = 3300 / 1024.0f;
const float bias = 50;

// test variables
float Input = 0, Output = 0;

sTune tuner = sTune(&Input, &Output, tuner.Mixed_PID, tuner.directIP, tuner.printALL);
/*                                         ZN_PID           directIP        serialOFF
                                           DampedOsc_PID    direct5T        printALL
                                           NoOvershoot_PID  reverseIP       printSUMMARY
                                           CohenCoon_PID    reverse5T       printDEBUG
                                           Mixed_PID
                                           ZN_PI
                                           DampedOsc_PI
                                           NoOvershoot_PI
                                           CohenCoon_PI
                                           Mixed_PI
*/
void setup() {
  analogReference(EXTERNAL); // AVR
  Serial.begin(115200);
  delay(5000);
  analogWrite(outputPin, outputStart);
  tuner.Configure(inputSpan, outputSpan, outputStart, outputStep, testTimeSec, settleTimeSec, samples);
}

void loop() {

  switch (tuner.Run()) {
    case tuner.inOut:
      Input = (analogRead(inputPin) / mvResolution) - bias;
      analogWrite(outputPin, Output);
      break;

    case tuner.tunings:
      analogWrite(outputPin, 0);
      tuner.SetTuningMethod(tuner.TuningMethod::ZN_PID);
      Serial.println(F(" ZN_PID"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::DampedOsc_PID);
      Serial.println(F(" DampedOsc_PID"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::NoOvershoot_PID);
      Serial.println(F(" NoOvershoot_PID"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::CohenCoon_PID);
      Serial.println(F(" CohenCoon_PID"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::Mixed_PID);
      Serial.println(F(" Mixed_PID"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::ZN_PI);
      Serial.println(F(" ZN_PI"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::DampedOsc_PI);
      Serial.println(F(" DampedOsc_PI"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::NoOvershoot_PI);
      Serial.println(F(" NoOvershoot_PI"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::CohenCoon_PI);
      Serial.println(F(" CohenCoon_PI"));
      PrintTunings();
      tuner.SetTuningMethod(tuner.TuningMethod::Mixed_PI);
      Serial.println(F(" Mixed_PI"));
      PrintTunings();
      break;
  }
}

void PrintTunings() {
  Serial.print(F("  Kp: ")); Serial.println(tuner.GetKp());
  Serial.print(F("  Ki: ")); Serial.print(tuner.GetKi()); Serial.print(F("  Ti: "));   Serial.println(tuner.GetTi());
  Serial.print(F("  Kd: ")); Serial.print(tuner.GetKd()); Serial.print(F("  Td: ")); Serial.println(tuner.GetTd());
  Serial.println();
}
```

### Test Results and All Tunings

```c++
 Sec: 9.39985  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 8.79974  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 8.19956  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 7.59948  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 6.99930  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 6.39912  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 5.79893  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 5.19880  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 4.59867  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 3.99856  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 3.39845  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 2.79833  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 2.19822  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 1.59808  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 0.99792  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 0.39776  pvInst: 21.3697  Settling  ⤳⤳⤳⤳
 Sec: 0.00000  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 0.60012  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 1.20019  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 1.80025  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 2.40033  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 3.00042  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 3.60051  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 4.20070  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 4.80078  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 5.40083  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 6.00090  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 6.60098  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 7.20104  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 7.80105  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 8.40121  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 9.00137  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 9.60138  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 10.20156  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 10.80172  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 11.40172  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 12.00178  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 12.60196  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 13.20198  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 13.80202  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 14.40206  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 15.00214  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 15.60223  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 16.20238  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 16.80256  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 17.40266  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 18.00280  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 18.60284  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 19.20286  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 19.80290  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 20.40300  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 21.00305  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 21.60316  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 22.20334  pvInst: 21.3697  pvAvg: 21.3697  pvTangent: 0.0000 →
 Sec: 22.80339  pvInst: 21.6800  pvAvg: 21.3759  pvTangent: 0.0062 ↗
 Sec: 23.40346  pvInst: 21.6800  pvAvg: 21.3821  pvTangent: 0.0124 ↗
 Sec: 24.00358  pvInst: 21.6800  pvAvg: 21.3883  pvTangent: 0.0186 ↗
 Sec: 24.60368  pvInst: 21.6800  pvAvg: 21.3945  pvTangent: 0.0248 ↗
 Sec: 25.20378  pvInst: 21.6800  pvAvg: 21.4007  pvTangent: 0.0310 ↗
 Sec: 25.80386  pvInst: 21.6800  pvAvg: 21.4069  pvTangent: 0.0372 ↗
 Sec: 26.40395  pvInst: 21.6800  pvAvg: 21.4131  pvTangent: 0.0434 ↗
 Sec: 27.00410  pvInst: 21.6800  pvAvg: 21.4193  pvTangent: 0.0496 ↗
 Sec: 27.60417  pvInst: 21.6800  pvAvg: 21.4256  pvTangent: 0.0559 ↗
 Sec: 28.20428  pvInst: 21.6800  pvAvg: 21.4318  pvTangent: 0.0621 ↗
 Sec: 28.80442  pvInst: 21.6800  pvAvg: 21.4380  pvTangent: 0.0683 ↗
 Sec: 29.40456  pvInst: 21.6800  pvAvg: 21.4442  pvTangent: 0.0745 ↗
 Sec: 30.00466  pvInst: 21.6800  pvAvg: 21.4504  pvTangent: 0.0807 ↗
 Sec: 30.60466  pvInst: 21.6800  pvAvg: 21.4566  pvTangent: 0.0869 ↗
 Sec: 31.20474  pvInst: 21.9903  pvAvg: 21.4690  pvTangent: 0.0993 ↗
 Sec: 31.80481  pvInst: 21.6800  pvAvg: 21.4752  pvTangent: 0.1055 ↗
 Sec: 32.40496  pvInst: 21.9903  pvAvg: 21.4876  pvTangent: 0.1179 ↗
 Sec: 33.00505  pvInst: 21.9903  pvAvg: 21.5000  pvTangent: 0.1303 ↗
 Sec: 33.60511  pvInst: 21.9903  pvAvg: 21.5124  pvTangent: 0.1427 ↗
 Sec: 34.20523  pvInst: 21.9903  pvAvg: 21.5248  pvTangent: 0.1552 ↗
 Sec: 34.80532  pvInst: 21.9903  pvAvg: 21.5373  pvTangent: 0.1676 ↗
 Sec: 35.40543  pvInst: 21.9903  pvAvg: 21.5497  pvTangent: 0.1800 ↗
 Sec: 36.00558  pvInst: 21.9903  pvAvg: 21.5621  pvTangent: 0.1924 ↗
 Sec: 36.60570  pvInst: 21.9903  pvAvg: 21.5745  pvTangent: 0.2048 ↗
 Sec: 37.20576  pvInst: 21.9903  pvAvg: 21.5869  pvTangent: 0.2172 ↗
 Sec: 37.80579  pvInst: 21.9903  pvAvg: 21.5993  pvTangent: 0.2296 ↗
 Sec: 38.40595  pvInst: 21.9903  pvAvg: 21.6117  pvTangent: 0.2420 ↗
 Sec: 39.00613  pvInst: 22.3006  pvAvg: 21.6304  pvTangent: 0.2607 ↗
 Sec: 39.60623  pvInst: 22.3006  pvAvg: 21.6490  pvTangent: 0.2793 ↗
 Sec: 40.20641  pvInst: 22.3006  pvAvg: 21.6676  pvTangent: 0.2979 ↗
 Sec: 40.80641  pvInst: 22.3006  pvAvg: 21.6862  pvTangent: 0.3165 ↗
 Sec: 41.40651  pvInst: 22.3006  pvAvg: 21.7048  pvTangent: 0.3351 ↗
 Sec: 42.00666  pvInst: 22.3006  pvAvg: 21.7234  pvTangent: 0.3537 ↗
 Sec: 42.60675  pvInst: 22.3006  pvAvg: 21.7421  pvTangent: 0.3724 ↗
 Sec: 43.20683  pvInst: 22.3006  pvAvg: 21.7607  pvTangent: 0.3910 ↗
 Sec: 43.80700  pvInst: 22.3006  pvAvg: 21.7793  pvTangent: 0.4096 ↗
 Sec: 44.40704  pvInst: 22.3006  pvAvg: 21.7979  pvTangent: 0.4282 ↗
 Sec: 45.00719  pvInst: 22.3006  pvAvg: 21.8165  pvTangent: 0.4468 ↗
 Sec: 45.60727  pvInst: 22.3006  pvAvg: 21.8352  pvTangent: 0.4655 ↗
 Sec: 46.20729  pvInst: 22.6109  pvAvg: 21.8600  pvTangent: 0.4903 ↗
 Sec: 46.80745  pvInst: 22.6109  pvAvg: 21.8848  pvTangent: 0.5151 ↗
 Sec: 47.40762  pvInst: 22.3006  pvAvg: 21.9034  pvTangent: 0.5337 ↗
 Sec: 48.00772  pvInst: 22.6109  pvAvg: 21.9282  pvTangent: 0.5585 ↗
 Sec: 48.60777  pvInst: 22.6109  pvAvg: 21.9531  pvTangent: 0.5834 ↗
 Sec: 49.20779  pvInst: 22.6109  pvAvg: 21.9779  pvTangent: 0.6082 ↗
 Sec: 49.80781  pvInst: 22.6109  pvAvg: 22.0027  pvTangent: 0.6330 ↗
 Sec: 50.40791  pvInst: 22.6109  pvAvg: 22.0275  pvTangent: 0.6578 ↗
 Sec: 51.00809  pvInst: 22.6109  pvAvg: 22.0524  pvTangent: 0.6827 ↗
 Sec: 51.60813  pvInst: 22.6109  pvAvg: 22.0772  pvTangent: 0.7075 ↗
 Sec: 52.20826  pvInst: 22.6109  pvAvg: 22.1020  pvTangent: 0.4220 ↘
 Sec: 52.80833  pvInst: 22.6109  pvAvg: 22.1206  pvTangent: 0.4406 ↗
 Sec: 53.40839  pvInst: 22.9212  pvAvg: 22.1455  pvTangent: 0.4655 ↗
 Sec: 54.00847  pvInst: 22.9212  pvAvg: 22.1703  pvTangent: 0.4903 ↗
 Sec: 54.60865  pvInst: 22.9212  pvAvg: 22.1951  pvTangent: 0.5151 ↗
 Sec: 55.20875  pvInst: 22.9212  pvAvg: 22.2199  pvTangent: 0.5399 ↗
 Sec: 55.80886  pvInst: 22.9212  pvAvg: 22.2448  pvTangent: 0.5648 ↗
 Sec: 56.40900  pvInst: 22.9212  pvAvg: 22.2696  pvTangent: 0.5896 ↗
 Sec: 57.00904  pvInst: 22.9212  pvAvg: 22.2944  pvTangent: 0.6144 ↗
 Sec: 57.60918  pvInst: 22.9212  pvAvg: 22.3192  pvTangent: 0.6392 ↗
 Sec: 58.20920  pvInst: 22.9212  pvAvg: 22.3440  pvTangent: 0.6640 ↗
 Sec: 58.80935  pvInst: 22.9212  pvAvg: 22.3689  pvTangent: 0.6889 ↗
 Sec: 59.40942  pvInst: 22.9212  pvAvg: 22.3937  pvTangent: 0.7137 ↗
 Sec: 60.00954  pvInst: 22.9212  pvAvg: 22.4185  pvTangent: 0.7385 ↗
 Sec: 60.60967  pvInst: 23.2315  pvAvg: 22.4496  pvTangent: 0.4592 ↘
 Sec: 61.20976  pvInst: 23.2315  pvAvg: 22.4744  pvTangent: 0.7944 ↗
 Sec: 61.80982  pvInst: 23.2315  pvAvg: 22.5054  pvTangent: 0.5151 ↘
 Sec: 62.40985  pvInst: 23.2315  pvAvg: 22.5302  pvTangent: 0.5399 ↗
 Sec: 63.00999  pvInst: 23.2315  pvAvg: 22.5551  pvTangent: 0.5648 ↗
 Sec: 63.61003  pvInst: 23.2315  pvAvg: 22.5799  pvTangent: 0.5896 ↗
 Sec: 64.21011  pvInst: 23.2315  pvAvg: 22.6047  pvTangent: 0.6144 ↗
 Sec: 64.81011  pvInst: 23.2315  pvAvg: 22.6295  pvTangent: 0.6392 ↗
 Sec: 65.41017  pvInst: 23.2315  pvAvg: 22.6543  pvTangent: 0.6640 ↗
 Sec: 66.01019  pvInst: 23.2315  pvAvg: 22.6792  pvTangent: 0.6889 ↗
 Sec: 66.61027  pvInst: 23.2315  pvAvg: 22.7040  pvTangent: 0.7137 ↗
 Sec: 67.21031  pvInst: 23.2315  pvAvg: 22.7288  pvTangent: 0.7385 ↗
 Sec: 67.81033  pvInst: 23.5418  pvAvg: 22.7599  pvTangent: 0.7696 ↗
 Sec: 68.41037  pvInst: 23.5418  pvAvg: 22.7909  pvTangent: 0.4903 ↘
 Sec: 69.01050  pvInst: 23.5418  pvAvg: 22.8157  pvTangent: 0.5151 ↗
 Sec: 69.61054  pvInst: 23.5418  pvAvg: 22.8405  pvTangent: 0.5399 ↗
 Sec: 70.21056  pvInst: 23.5418  pvAvg: 22.8654  pvTangent: 0.5648 ↗
 Sec: 70.81063  pvInst: 23.5418  pvAvg: 22.8902  pvTangent: 0.5896 ↗
 Sec: 71.41062  pvInst: 23.5418  pvAvg: 22.9150  pvTangent: 0.6144 ↗
 Sec: 72.01078  pvInst: 23.5418  pvAvg: 22.9398  pvTangent: 0.6392 ↗
 Sec: 72.61083  pvInst: 23.5418  pvAvg: 22.9647  pvTangent: 0.6640 ↗
 Sec: 73.21086  pvInst: 23.5418  pvAvg: 22.9895  pvTangent: 0.6889 ↗
 Sec: 73.81092  pvInst: 23.5418  pvAvg: 23.0143  pvTangent: 0.7137 ↗
 Sec: 74.41108  pvInst: 23.8521  pvAvg: 23.0453  pvTangent: 0.7447 ↗
 Sec: 75.01110  pvInst: 23.5418  pvAvg: 23.0702  pvTangent: 0.7696 ↗
 Sec: 75.61114  pvInst: 23.8521  pvAvg: 23.1012  pvTangent: 0.4903 ↘
 Sec: 76.21115  pvInst: 23.8521  pvAvg: 23.1260  pvTangent: 0.5151 ↗
 Sec: 76.81115  pvInst: 23.8521  pvAvg: 23.1508  pvTangent: 0.8502 ↗
 Sec: 77.41121  pvInst: 23.8521  pvAvg: 23.1819  pvTangent: 0.5710 ↘
 Sec: 78.01127  pvInst: 23.8521  pvAvg: 23.2067  pvTangent: 0.5958 ↗
 Sec: 78.61130  pvInst: 23.8521  pvAvg: 23.2315  pvTangent: 0.6206 ↗
 Sec: 79.21134  pvInst: 23.8521  pvAvg: 23.2563  pvTangent: 0.6454 ↗
 Sec: 79.81151  pvInst: 23.8521  pvAvg: 23.2812  pvTangent: 0.6703 ↗
 Sec: 80.41152  pvInst: 23.8521  pvAvg: 23.3060  pvTangent: 0.6951 ↗
 Sec: 81.01155  pvInst: 23.8521  pvAvg: 23.3308  pvTangent: 0.7199 ↗
 Sec: 81.61156  pvInst: 23.8521  pvAvg: 23.3556  pvTangent: 0.7447 ↗
 Sec: 82.21163  pvInst: 24.1624  pvAvg: 23.3867  pvTangent: 0.7758 ↗
 Sec: 82.81171  pvInst: 24.1624  pvAvg: 23.4177  pvTangent: 0.4965 ↘
 Sec: 83.41171  pvInst: 24.1624  pvAvg: 23.4425  pvTangent: 0.5213 ↗
 Sec: 84.01184  pvInst: 24.1624  pvAvg: 23.4673  pvTangent: 0.5461 ↗
 Sec: 84.61183  pvInst: 24.1624  pvAvg: 23.4922  pvTangent: 0.5710 ↗
 Sec: 85.21198  pvInst: 24.1624  pvAvg: 23.5170  pvTangent: 0.5958 ↗
 Sec: 85.81209  pvInst: 24.1624  pvAvg: 23.5418  pvTangent: 0.6206 ↗
 Sec: 86.41209  pvInst: 24.1624  pvAvg: 23.5666  pvTangent: 0.6454 ↗
 Sec: 87.01217  pvInst: 24.1624  pvAvg: 23.5915  pvTangent: 0.6703 ↗
 Sec: 87.61231  pvInst: 24.1624  pvAvg: 23.6163  pvTangent: 0.6951 ↗
 Sec: 88.21235  pvInst: 24.1624  pvAvg: 23.6411  pvTangent: 0.7199 ↗
 Sec: 88.81249  pvInst: 24.1624  pvAvg: 23.6659  pvTangent: 0.7447 ↗
 Sec: 89.41249  pvInst: 24.4727  pvAvg: 23.6970  pvTangent: 0.7758 ↗
 Sec: 90.01268  pvInst: 24.1624  pvAvg: 23.7218  pvTangent: 0.4903 ↘
 Sec: 90.61268  pvInst: 24.4727  pvAvg: 23.7466  pvTangent: 0.5151 ↗
 Sec: 91.21282  pvInst: 24.4727  pvAvg: 23.7714  pvTangent: 0.5399 ↗
 Sec: 91.81288  pvInst: 24.4727  pvAvg: 23.7963  pvTangent: 0.5648 ↗
 Sec: 92.41307  pvInst: 24.4727  pvAvg: 23.8211  pvTangent: 0.5896 ↗
 Sec: 93.01320  pvInst: 24.4727  pvAvg: 23.8459  pvTangent: 0.6144 ↗
 Sec: 93.61325  pvInst: 24.4727  pvAvg: 23.8707  pvTangent: 0.6392 ↗
 Sec: 94.21338  pvInst: 24.4727  pvAvg: 23.8956  pvTangent: 0.6640 ↗

 Controller Action: directIP
 Tuning Method:     Mixed_PID

 Output Start:      0.00
 Output Step:       25.00
 Sample Sec:        0.60000

 Pv Start:          21.3697
 Pv Max:            26.8072
 Pv Diff:           5.4375

 Process Gain:      0.6933
 Dead Time Sec:     24.60368
 Tau Sec:           163.41787

 Tau/Dead Time:     6.6 (easy to control)
 Tau/Sample Period: 272.4 (good sample rate)

  Kp: 3.89
  Ki: 0.08  Ti: 12.27
  Kd: 0.44  Td: 2.28

 ZN_PID
  Kp: 0.64
  Ki: 0.06  Ti: 16.41
  Kd: 0.24  Td: 4.10

 DampedOsc_PID
  Kp: 0.71
  Ki: 0.13  Ti: 7.57
  Kd: 0.33  Td: 3.03

 NoOvershoot_PID
  Kp: 5.75
  Ki: 0.04  Ti: 27.24
  Kd: 0.49  Td: 2.05

 CohenCoon_PID
  Kp: 8.47
  Ki: 0.10  Ti: 10.40
  Kd: 0.69  Td: 1.45

 Mixed_PID
  Kp: 3.89
  Ki: 0.08  Ti: 12.27
  Kd: 0.44  Td: 2.28

 ZN_PI
  Kp: 0.48
  Ki: 0.04  Ti: 27.34
  Kd: 0.00  Td: 0.00

 DampedOsc_PI
  Kp: 0.53
  Ki: 0.10  Ti: 10.48
  Kd: 0.00  Td: 0.00

 NoOvershoot_PI
  Kp: 3.35
  Ki: 0.03  Ti: 32.69
  Kd: 0.00  Td: 0.00

 CohenCoon_PI
  Kp: 5.65
  Ki: 0.10  Ti: 10.40
  Kd: 0.00  Td: 0.00

 Mixed_PI
  Kp: 2.50
  Ki: 0.06  Ti: 15.46
  Kd: 0.00  Td: 0.00
```



### Test Comments

- This test run reports Tau (163 sec) that's close to the benchmark (174 sec).
- This test took only 94 seconds complete and report the tuning parameters for all tuning rules (10 sets of Kp, Ki, Kd Ti, Td) .
