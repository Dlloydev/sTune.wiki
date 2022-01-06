## Step Test 0-255

### Hardware

|                            Board                             |                            Sensor                            |                            Heater                            |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![image](https://user-images.githubusercontent.com/63488701/148284811-44dfea0b-3946-45e7-aab8-04d73a99737c.png)[TCLab (Arduino Leonardo)](http://apmonitor.com/pdc/index.php/Main/ArduinoTemperatureControl) | ![image](https://user-images.githubusercontent.com/63488701/148284389-f9b7d6ba-b14f-490f-a008-04fb329dee6e.png)[TMP36GZ Thermistor](https://apmonitor.com/pdc/index.php/Main/TCLabSensor) | ![image](https://user-images.githubusercontent.com/63488701/148286496-f03fb73f-30fa-4242-a93d-ad23830bf672.png)[TIP31C](https://apmonitor.com/pdc/index.php/Main/TCLabActuator) |

From the TCLab's [benchmark](https://raw.githubusercontent.com/APMonitor/arduino/master/CACE_2020_Preprint.pdf), the dominant time constant (τ ) is 2.9 min. This inflection point step test will attempt to get tuning parameters for a step change of 255 (from PWM duty = 0 to PWM duty =255). Tested using Arduino 1.8.15 on Windows10, Installed library is sTune 1.0.3.

### Test Code

```c++
#include <sTune.h>

const uint8_t inputPin = 0;
const uint8_t outputPin = 3;

//user settings
const uint32_t testTimeSec = 300;
const float outputStart = 0;
const float outputStep = 255;
const uint16_t samples = 500;
const uint32_t settleTimeSec = 15;

//input constants
const float mvResolution = 3300 / 1024.0f;
const float bias = 50;

float Input = 0, Output = 0;

sTune tuner = sTune(&Input, &Output, tuner.zieglerNicholsPID, tuner.directIP, tuner.printALL);

void setup() {
  analogReference(EXTERNAL);
  Serial.begin(115200);
  delay(5000);
  analogWrite(outputPin, outputStart);
  tuner.Configure(outputStart, outputStep, testTimeSec, settleTimeSec, samples);
}

void loop() {

  switch (tuner.Run()) {
    case tuner.inOut:
      Input = (analogRead(inputPin) / mvResolution) - bias;
      analogWrite(outputPin, Output);
      break;
  }
}
```

### Test Results

```c++
 Sec: 9.99891  pvInst: 0.0000  Settling  ⤳⤳⤳⤳
 Sec: 9.39888  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 8.79882  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 8.19864  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 7.59846  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 6.99826  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 6.39811  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 5.79800  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 5.19787  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 4.59774  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 3.99763  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 3.39750  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 2.79741  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 2.19723  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 1.59707  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 0.99696  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 0.39683  pvInst: 21.9903  Settling  ⤳⤳⤳⤳
 Sec: 0.00000  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 0.60017  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 1.20029  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 1.80044  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 2.40044  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 3.00047  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 3.60056  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 4.20057  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 4.80064  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 5.40074  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 6.00087  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 6.60089  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 7.20094  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 7.80109  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 8.40115  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 9.00132  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 9.60144  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 10.20148  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 10.80165  pvAvg: 21.9965  pvTangent: 0.0062 ↗
 Sec: 11.40175  pvAvg: 22.0027  pvTangent: 0.0124 ↗
 Sec: 12.00186  pvAvg: 22.0089  pvTangent: 0.0186 ↗
 Sec: 12.60191  pvAvg: 22.0151  pvTangent: 0.0248 ↗
 Sec: 13.20198  pvAvg: 22.0213  pvTangent: 0.0310 ↗
 Sec: 13.80209  pvAvg: 22.0275  pvTangent: 0.0372 ↗
 Sec: 14.40219  pvAvg: 22.0337  pvTangent: 0.0434 ↗
 Sec: 15.00224  pvAvg: 22.0462  pvTangent: 0.0559 ↗
 Sec: 15.60225  pvAvg: 22.0586  pvTangent: 0.0683 ↗
 Sec: 16.20242  pvAvg: 22.0772  pvTangent: 0.0869 ↗
 Sec: 16.80247  pvAvg: 22.0958  pvTangent: 0.1055 ↗
 Sec: 17.40257  pvAvg: 22.1144  pvTangent: 0.1241 ↗
 Sec: 18.00275  pvAvg: 22.1392  pvTangent: 0.1489 ↗
 Sec: 18.60280  pvAvg: 22.1641  pvTangent: 0.1738 ↗
 Sec: 19.20281  pvAvg: 22.1951  pvTangent: 0.2048 ↗
 Sec: 19.80284  pvAvg: 22.2261  pvTangent: 0.2358 ↗
 Sec: 20.40285  pvAvg: 22.2634  pvTangent: 0.2731 ↗
 Sec: 21.00287  pvAvg: 22.3006  pvTangent: 0.3103 ↗
 Sec: 21.60292  pvAvg: 22.3440  pvTangent: 0.3537 ↗
 Sec: 22.20307  pvAvg: 22.3875  pvTangent: 0.3972 ↗
 Sec: 22.80320  pvAvg: 22.4371  pvTangent: 0.4468 ↗
 Sec: 23.40332  pvAvg: 22.4868  pvTangent: 0.4965 ↗
 Sec: 24.00338  pvAvg: 22.5426  pvTangent: 0.5523 ↗
 Sec: 24.60356  pvAvg: 22.5985  pvTangent: 0.6082 ↗
 Sec: 25.20363  pvAvg: 22.6606  pvTangent: 0.6703 ↗
 Sec: 25.80378  pvAvg: 22.7288  pvTangent: 0.7385 ↗
 Sec: 26.40390  pvAvg: 22.7971  pvTangent: 0.8068 ↗
 Sec: 27.00400  pvAvg: 22.8716  pvTangent: 0.8813 ↗
 Sec: 27.60412  pvAvg: 22.9522  pvTangent: 0.9619 ↗
 Sec: 28.20414  pvAvg: 23.0329  pvTangent: 1.0426 ↗
 Sec: 28.80420  pvAvg: 23.1198  pvTangent: 1.1295 ↗
 Sec: 29.40436  pvAvg: 23.2129  pvTangent: 1.2226 ↗
 Sec: 30.00445  pvAvg: 23.3122  pvTangent: 1.3219 ↗
 Sec: 30.60458  pvAvg: 23.4115  pvTangent: 1.4212 ↗
 Sec: 31.20466  pvAvg: 23.5170  pvTangent: 1.5267 ↗
 Sec: 31.80472  pvAvg: 23.6287  pvTangent: 1.6384 ↗
 Sec: 32.40475  pvAvg: 23.7466  pvTangent: 1.7563 ↗
 Sec: 33.00488  pvAvg: 23.8645  pvTangent: 1.8742 ↗
 Sec: 33.60499  pvAvg: 23.9887  pvTangent: 1.9984 ↗
 Sec: 34.20510  pvAvg: 24.1190  pvTangent: 2.1287 ↗
 Sec: 34.80521  pvAvg: 24.2555  pvTangent: 2.2652 ↗
 Sec: 35.40532  pvAvg: 24.3920  pvTangent: 2.4017 ↗
 Sec: 36.00547  pvAvg: 24.5348  pvTangent: 2.5445 ↗
 Sec: 36.60556  pvAvg: 24.6837  pvTangent: 2.6934 ↗
 Sec: 37.20557  pvAvg: 24.8389  pvTangent: 2.8486 ↗
 Sec: 37.80567  pvAvg: 25.0002  pvTangent: 3.0099 ↗
 Sec: 38.40583  pvAvg: 25.1616  pvTangent: 3.1713 ↗
 Sec: 39.00592  pvAvg: 25.3292  pvTangent: 3.3389 ↗
 Sec: 39.60608  pvAvg: 25.5029  pvTangent: 3.5126 ↗
 Sec: 40.20627  pvAvg: 25.6829  pvTangent: 3.3823 ↘
 Sec: 40.80627  pvAvg: 25.8629  pvTangent: 3.5623 ↗
 Sec: 41.40641  pvAvg: 26.0429  pvTangent: 3.7423 ↗
 Sec: 42.00651  pvAvg: 26.2290  pvTangent: 3.9284 ↗
 Sec: 42.60667  pvAvg: 26.4214  pvTangent: 4.1208 ↗
 Sec: 43.20683  pvAvg: 26.6200  pvTangent: 4.3194 ↗
 Sec: 43.80691  pvAvg: 26.8248  pvTangent: 4.5242 ↗
 Sec: 44.40706  pvAvg: 27.0358  pvTangent: 4.4249 ↘
 Sec: 45.00716  pvAvg: 27.2406  pvTangent: 4.6297 ↗
 Sec: 45.60731  pvAvg: 27.4516  pvTangent: 4.5304 ↘
 Sec: 46.20740  pvAvg: 27.6626  pvTangent: 4.7414 ↗
 Sec: 46.80743  pvAvg: 27.8798  pvTangent: 4.9586 ↗
 Sec: 47.40757  pvAvg: 28.1033  pvTangent: 4.8718 ↘
 Sec: 48.00775  pvAvg: 28.3267  pvTangent: 5.0952 ↗
 Sec: 48.60778  pvAvg: 28.5501  pvTangent: 5.0083 ↘
 Sec: 49.20793  pvAvg: 28.7735  pvTangent: 5.2317 ↗
 Sec: 49.80808  pvAvg: 29.0031  pvTangent: 5.1510 ↘
 Sec: 50.40819  pvAvg: 29.2328  pvTangent: 5.3806 ↗
 Sec: 51.00835  pvAvg: 29.4624  pvTangent: 5.3000 ↘
 Sec: 51.60850  pvAvg: 29.6920  pvTangent: 5.5296 ↗
 Sec: 52.20867  pvAvg: 29.9278  pvTangent: 5.4551 ↘
 Sec: 52.80870  pvAvg: 30.1637  pvTangent: 5.6910 ↗
 Sec: 53.40888  pvAvg: 30.4057  pvTangent: 5.6227 ↘
 Sec: 54.00889  pvAvg: 30.6477  pvTangent: 5.8647 ↗
 Sec: 54.60908  pvAvg: 30.8898  pvTangent: 5.7965 ↘
 Sec: 55.20908  pvAvg: 31.1318  pvTangent: 5.7282 ↘
 Sec: 55.80912  pvAvg: 31.3739  pvTangent: 5.9702 ↗
 Sec: 56.40929  pvAvg: 31.6221  pvTangent: 5.9082 ↘
 Sec: 57.00932  pvAvg: 31.8703  pvTangent: 5.8461 ↘
 Sec: 57.60947  pvAvg: 32.1186  pvTangent: 6.0943 ↗
 Sec: 58.20949  pvAvg: 32.3668  pvTangent: 6.0323 ↘
 Sec: 58.80951  pvAvg: 32.6151  pvTangent: 5.9702 ↘
 Sec: 59.40951  pvAvg: 32.8633  pvTangent: 5.9082 ↘
 Sec: 60.00951  pvAvg: 33.1116  pvTangent: 6.1564 ↗
 Sec: 60.60968  pvAvg: 33.3598  pvTangent: 6.0943 ↘
 Sec: 61.20985  pvAvg: 33.6080  pvTangent: 6.0323 ↘
 Sec: 61.81003  pvAvg: 33.8563  pvTangent: 5.9702 ↘
 Sec: 62.41007  pvAvg: 34.1045  pvTangent: 6.2185 ↗
 Sec: 63.01008  pvAvg: 34.3590  pvTangent: 6.1626 ↘
 Sec: 63.61008  pvAvg: 34.6072  pvTangent: 6.1005 ↘
 Sec: 64.21010  pvAvg: 34.8555  pvTangent: 6.0385 ↘
 Sec: 64.81011  pvAvg: 35.1037  pvTangent: 6.2867 ↗
 Sec: 65.41029  pvAvg: 35.3581  pvTangent: 6.2309 ↘
 Sec: 66.01045  pvAvg: 35.6126  pvTangent: 6.1750 ↘
 Sec: 66.61045  pvAvg: 35.8670  pvTangent: 6.1192 ↘
 Sec: 67.21047  pvAvg: 36.1153  pvTangent: 6.0571 ↘
 Sec: 67.81051  pvAvg: 36.3635  pvTangent: 6.3053 ↗
 Sec: 68.41055  pvAvg: 36.6180  pvTangent: 6.2495 ↘
 Sec: 69.01058  pvAvg: 36.8724  pvTangent: 6.1936 ↘
 Sec: 69.61058  pvAvg: 37.1269  pvTangent: 6.1378 ↘
 Sec: 70.21063  pvAvg: 37.3751  pvTangent: 6.0757 ↘
 Sec: 70.81066  pvAvg: 37.6234  pvTangent: 6.3240 ↗
 Sec: 71.41068  pvAvg: 37.8778  pvTangent: 6.2681 ↘
 Sec: 72.01074  pvAvg: 38.1323  pvTangent: 6.2123 ↘
 Sec: 72.61077  pvAvg: 38.3805  pvTangent: 6.1502 ↘
 Sec: 73.21080  pvAvg: 38.6287  pvTangent: 6.0881 ↘
 Sec: 73.81083  pvAvg: 38.8770  pvTangent: 6.0261 ↘
 Sec: 74.41101  pvAvg: 39.1190  pvTangent: 6.2681 ↗
 Sec: 75.01104  pvAvg: 39.3673  pvTangent: 6.2060 ↘
 Sec: 75.61106  pvAvg: 39.6155  pvTangent: 6.1440 ↘
 Sec: 76.21109  pvAvg: 39.8637  pvTangent: 6.0819 ↘
 Sec: 76.81112  pvAvg: 40.1120  pvTangent: 6.0199 ↘
 Sec: 77.41115  pvAvg: 40.3540  pvTangent: 5.9516 ↘
 Sec: 78.01117  pvAvg: 40.5961  pvTangent: 6.1936 ↗
 Sec: 78.61119  pvAvg: 40.8443  pvTangent: 6.1316 ↘
 Sec: 79.21136  pvAvg: 41.0863  pvTangent: 6.0633 ↘
 Sec: 79.81153  pvAvg: 41.3284  pvTangent: 5.9950 ↘
 Sec: 80.41154  pvAvg: 41.5704  pvTangent: 6.2371 ↗
 Sec: 81.01171  pvAvg: 41.8186  pvTangent: 6.1750 ↘
 Sec: 81.61171  pvAvg: 42.0669  pvTangent: 6.1129 ↘
 Sec: 82.21187  pvAvg: 42.3089  pvTangent: 6.0447 ↘
 Sec: 82.81204  pvAvg: 42.5510  pvTangent: 5.9764 ↘
 Sec: 83.41220  pvAvg: 42.7930  pvTangent: 5.9081 ↘
 Sec: 84.01235  pvAvg: 43.0288  pvTangent: 6.1440 ↗
 Sec: 84.61253  pvAvg: 43.2709  pvTangent: 6.0757 ↘
 Sec: 85.21253  pvAvg: 43.5129  pvTangent: 6.0074 ↘
 Sec: 85.81268  pvAvg: 43.7487  pvTangent: 5.9330 ↘
 Sec: 86.41285  pvAvg: 43.9846  pvTangent: 5.8585 ↘
 Sec: 87.01287  pvAvg: 44.2204  pvTangent: 5.7840 ↘
 Sec: 87.61304  pvAvg: 44.4562  pvTangent: 6.0199 ↗
 Sec: 88.21321  pvAvg: 44.6921  pvTangent: 5.9454 ↘

 Controller Action: directIP
 Tuning Rule: zieglerNicholsPID

 Output Start:    0.00
 Output Step:     255.00
 Sample Sec:      0.60000

 Pv Start:        21.9903
 Pv Max:          64.8189
 Pv Diff:         42.8286

 Process Gain:    0.1680
 Dead Time Sec:   13.20198
 Tau Sec:         185.90757
 Easy to control: Tau/Dead Time = 14.1

 Kp:              0.1008
 Ki:              0.0095
 Kd:              0.0390
```

### Test Comments

- Repeated tests produced reasonably repeatable results.
- Noise and poor resolution of readings did not cause test failure.
- This test repesents 255⁄255 (100%) change in output.
- The TCLab was placed open air at room temperature.

