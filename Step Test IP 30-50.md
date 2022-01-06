## Step Test 30-50

### Hardware

|                            Board                             |                            Sensor                            |                            Heater                            |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![image](https://user-images.githubusercontent.com/63488701/148284811-44dfea0b-3946-45e7-aab8-04d73a99737c.png)[TCLab (Arduino Leonardo)](http://apmonitor.com/pdc/index.php/Main/ArduinoTemperatureControl) | ![image](https://user-images.githubusercontent.com/63488701/148284389-f9b7d6ba-b14f-490f-a008-04fb329dee6e.png)[TMP36GZ Thermistor](https://apmonitor.com/pdc/index.php/Main/TCLabSensor) | ![image](https://user-images.githubusercontent.com/63488701/148286496-f03fb73f-30fa-4242-a93d-ad23830bf672.png)[TIP31C](https://apmonitor.com/pdc/index.php/Main/TCLabActuator) |

From the TCLab's [benchmark](https://raw.githubusercontent.com/APMonitor/arduino/master/CACE_2020_Preprint.pdf), the dominant time constant (τ ) is 2.9 min. This inflection point step test will attempt to get tuning parameters for a step change of 20 (from PWM duty = 30 to PWM duty =50). Tested using Arduino 1.8.15 on Windows10, Installed library is sTune 1.0.3.

### Test Code

```c++
#include <sTune.h>

const uint8_t inputPin = 0;
const uint8_t outputPin = 3;

//user settings
const uint32_t testTimeSec = 300;
const float outputStart = 30;
const float outputStep = 50;
const uint16_t samples = 500;
const uint32_t settleTimeSec = 600; // 10 minutes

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
 Sec: 594.99890  pvInst: 0.0000  Settling  ⤳⤳⤳⤳
 Sec: 594.39886  pvInst: 28.8170  Settling  ⤳⤳⤳⤳
 Sec: 593.79876  pvInst: 28.8170  Settling  ⤳⤳⤳⤳
 Sec: 593.19866  pvInst: 28.8170  Settling  ⤳⤳⤳⤳
 ........................................
 Sec: 10.50086  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 9.90074  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 9.30054  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 8.70042  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 8.10022  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 7.50003  pvInst: 33.1612  Settling  ⤳⤳⤳⤳
 Sec: 6.89990  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 6.29978  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 5.69965  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 5.09952  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 4.49933  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 3.89926  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 3.29907  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 2.69894  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 2.09882  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 1.49862  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 0.89850  pvInst: 32.8509  Settling  ⤳⤳⤳⤳
 Sec: 0.29830  pvInst: 33.1612  Settling  ⤳⤳⤳⤳
 Sec: 0.00000  pvAvg: 33.1612  pvTangent: 0.0000 →
 Sec: 0.60000  pvAvg: 33.1612  pvTangent: 0.0000 →
 Sec: 1.20002  pvAvg: 33.1612  pvTangent: 0.0000 →
 Sec: 1.80015  pvAvg: 33.1612  pvTangent: 0.0000 →
 Sec: 2.40022  pvAvg: 33.1612  pvTangent: 0.0000 →
 Sec: 3.00032  pvAvg: 33.1612  pvTangent: 0.0000 →
 Sec: 3.60042  pvAvg: 33.1550  pvTangent: -0.0062 ↘
 Sec: 4.20058  pvAvg: 33.1488  pvTangent: -0.0124 ↘
 Sec: 4.80075  pvAvg: 33.1426  pvTangent: -0.0186 ↘
 Sec: 5.40085  pvAvg: 33.1364  pvTangent: -0.0248 ↘
 Sec: 6.00094  pvAvg: 33.1302  pvTangent: -0.0310 ↘
 Sec: 6.60104  pvAvg: 33.1240  pvTangent: -0.0372 ↘
 Sec: 7.20115  pvAvg: 33.1178  pvTangent: -0.0434 ↘
 Sec: 7.80126  pvAvg: 33.1116  pvTangent: -0.0496 ↘
 Sec: 8.40141  pvAvg: 33.1116  pvTangent: -0.0496 →
 Sec: 9.00149  pvAvg: 33.1054  pvTangent: -0.0559 ↘
 Sec: 9.60162  pvAvg: 33.0991  pvTangent: -0.0621 ↘
 Sec: 10.20174  pvAvg: 33.0929  pvTangent: -0.0683 ↘
 Sec: 10.80189  pvAvg: 33.0867  pvTangent: -0.0745 ↘
 Sec: 11.40201  pvAvg: 33.0805  pvTangent: -0.0807 ↘
 Sec: 12.00218  pvAvg: 33.0743  pvTangent: -0.0869 ↘
 Sec: 12.60231  pvAvg: 33.0743  pvTangent: -0.0869 →
 Sec: 13.20242  pvAvg: 33.0743  pvTangent: -0.0869 →
 Sec: 13.80253  pvAvg: 33.0743  pvTangent: -0.0869 →
 Sec: 14.40269  pvAvg: 33.0681  pvTangent: -0.0931 ↘
 Sec: 15.00283  pvAvg: 33.0619  pvTangent: -0.0993 ↘
 Sec: 15.60292  pvAvg: 33.0619  pvTangent: -0.0993 →
 Sec: 16.20301  pvAvg: 33.0619  pvTangent: -0.0993 →
 Sec: 16.80308  pvAvg: 33.0557  pvTangent: -0.1055 ↘
 Sec: 17.40315  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 18.00316  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 18.60320  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 19.20320  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 19.80336  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 20.40354  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 21.00372  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 21.60390  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 22.20393  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 22.80395  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 23.40405  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 24.00407  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 24.60408  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 25.20425  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 25.80431  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 26.40449  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 27.00452  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 27.60457  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 28.20464  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 28.80481  pvAvg: 33.0557  pvTangent: -0.1055 →
 Sec: 29.40494  pvAvg: 33.0619  pvTangent: -0.0993 ↗
 Sec: 30.00507  pvAvg: 33.0681  pvTangent: -0.0931 ↗
 Sec: 30.60519  pvAvg: 33.0743  pvTangent: -0.0869 ↗
 Sec: 31.20532  pvAvg: 33.0805  pvTangent: -0.0807 ↗
 Sec: 31.80546  pvAvg: 33.0867  pvTangent: -0.0745 ↗
 Sec: 32.40562  pvAvg: 33.0929  pvTangent: -0.0683 ↗
 Sec: 33.00573  pvAvg: 33.0991  pvTangent: 0.2482 ↗
 Sec: 33.60581  pvAvg: 33.1116  pvTangent: 0.2607 ↗
 Sec: 34.20597  pvAvg: 33.1240  pvTangent: 0.2731 ↗
 Sec: 34.80612  pvAvg: 33.1364  pvTangent: 0.2855 ↗
 Sec: 35.40629  pvAvg: 33.1488  pvTangent: 0.2979 ↗
 Sec: 36.00643  pvAvg: 33.1612  pvTangent: 0.3103 ↗
 Sec: 36.60657  pvAvg: 33.1736  pvTangent: 0.3227 ↗
 Sec: 37.20672  pvAvg: 33.1860  pvTangent: 0.3351 ↗
 Sec: 37.80681  pvAvg: 33.1984  pvTangent: 0.0372 ↘
 Sec: 38.40697  pvAvg: 33.2047  pvTangent: 0.3537 ↗
 Sec: 39.00698  pvAvg: 33.2171  pvTangent: 0.3662 ↗
 Sec: 39.60698  pvAvg: 33.2295  pvTangent: 0.3786 ↗
 Sec: 40.20707  pvAvg: 33.2419  pvTangent: 0.3910 ↗
 Sec: 40.80713  pvAvg: 33.2605  pvTangent: 0.4096 ↗
 Sec: 41.40717  pvAvg: 33.2791  pvTangent: 0.4282 ↗
 Sec: 42.00725  pvAvg: 33.2977  pvTangent: 0.1365 ↘
 Sec: 42.60739  pvAvg: 33.3102  pvTangent: 0.1489 ↗
 Sec: 43.20740  pvAvg: 33.3226  pvTangent: 0.1614 ↗
 Sec: 43.80743  pvAvg: 33.3350  pvTangent: 0.4841 ↗
 Sec: 44.40746  pvAvg: 33.3536  pvTangent: 0.5027 ↗
 Sec: 45.00750  pvAvg: 33.3722  pvTangent: 0.2110 ↘
 Sec: 45.60751  pvAvg: 33.3846  pvTangent: 0.2234 ↗
 Sec: 46.20759  pvAvg: 33.3970  pvTangent: 0.5461 ↗
 Sec: 46.80764  pvAvg: 33.4157  pvTangent: 0.2544 ↘
 Sec: 47.40778  pvAvg: 33.4281  pvTangent: 0.2669 ↗
 Sec: 48.00782  pvAvg: 33.4405  pvTangent: 0.2793 ↗
 Sec: 48.60784  pvAvg: 33.4529  pvTangent: 0.2917 ↗
 Sec: 49.20788  pvAvg: 33.4653  pvTangent: 0.3041 ↗
 Sec: 49.80793  pvAvg: 33.4777  pvTangent: 0.3165 ↗
 Sec: 50.40800  pvAvg: 33.4901  pvTangent: 0.3289 ↗
 Sec: 51.00814  pvAvg: 33.5087  pvTangent: 0.3475 ↗
 Sec: 51.60829  pvAvg: 33.5274  pvTangent: 0.3662 ↗
 Sec: 52.20846  pvAvg: 33.5460  pvTangent: 0.3848 ↗
 Sec: 52.80856  pvAvg: 33.5646  pvTangent: 0.4034 ↗
 Sec: 53.40866  pvAvg: 33.5832  pvTangent: 0.4220 ↗
 Sec: 54.00867  pvAvg: 33.6018  pvTangent: 0.4406 ↗
 Sec: 54.60884  pvAvg: 33.6267  pvTangent: 0.4655 ↗
 Sec: 55.20893  pvAvg: 33.6515  pvTangent: 0.4903 ↗
 Sec: 55.80909  pvAvg: 33.6763  pvTangent: 0.5151 ↗
 Sec: 56.40910  pvAvg: 33.7011  pvTangent: 0.5399 ↗
 Sec: 57.00923  pvAvg: 33.7260  pvTangent: 0.5648 ↗
 Sec: 57.60941  pvAvg: 33.7446  pvTangent: 0.5834 ↗
 Sec: 58.20951  pvAvg: 33.7632  pvTangent: 0.6020 ↗
 Sec: 58.80967  pvAvg: 33.7818  pvTangent: 0.3103 ↘
 Sec: 59.40982  pvAvg: 33.7942  pvTangent: 0.3227 ↗
 Sec: 60.00999  pvAvg: 33.8066  pvTangent: 0.3351 ↗
 Sec: 60.61005  pvAvg: 33.8253  pvTangent: 0.3537 ↗
 Sec: 61.21013  pvAvg: 33.8439  pvTangent: 0.3724 ↗
 Sec: 61.81014  pvAvg: 33.8625  pvTangent: 0.3910 ↗
 Sec: 62.41033  pvAvg: 33.8811  pvTangent: 0.4096 ↗
 Sec: 63.01033  pvAvg: 33.8997  pvTangent: 0.4282 ↗
 Sec: 63.61049  pvAvg: 33.9183  pvTangent: 0.4468 ↗
 Sec: 64.21049  pvAvg: 33.9370  pvTangent: 0.4655 ↗
 Sec: 64.81053  pvAvg: 33.9556  pvTangent: 0.4841 ↗
 Sec: 65.41069  pvAvg: 33.9742  pvTangent: 0.5027 ↗
 Sec: 66.01085  pvAvg: 33.9928  pvTangent: 0.5213 ↗
 Sec: 66.61087  pvAvg: 34.0114  pvTangent: 0.5399 ↗
 Sec: 67.21091  pvAvg: 34.0301  pvTangent: 0.5585 ↗
 Sec: 67.81098  pvAvg: 34.0487  pvTangent: 0.5772 ↗
 Sec: 68.41107  pvAvg: 34.0673  pvTangent: 0.5958 ↗
 Sec: 69.01117  pvAvg: 34.0859  pvTangent: 0.6144 ↗
 Sec: 69.61122  pvAvg: 34.1045  pvTangent: 0.6330 ↗
 Sec: 70.21125  pvAvg: 34.1231  pvTangent: 0.3413 ↘
 Sec: 70.81136  pvAvg: 34.1418  pvTangent: 0.3600 ↗
 Sec: 71.41136  pvAvg: 34.1604  pvTangent: 0.3786 ↗
 Sec: 72.01142  pvAvg: 34.1790  pvTangent: 0.3972 ↗
 Sec: 72.61159  pvAvg: 34.1976  pvTangent: 0.4158 ↗
 Sec: 73.21166  pvAvg: 34.2162  pvTangent: 0.4344 ↗
 Sec: 73.81176  pvAvg: 34.2349  pvTangent: 0.4530 ↗
 Sec: 74.41179  pvAvg: 34.2535  pvTangent: 0.4717 ↗
 Sec: 75.01184  pvAvg: 34.2721  pvTangent: 0.4903 ↗
 Sec: 75.61187  pvAvg: 34.2907  pvTangent: 0.5089 ↗
 Sec: 76.21206  pvAvg: 34.3093  pvTangent: 0.5275 ↗
 Sec: 76.81221  pvAvg: 34.3342  pvTangent: 0.5523 ↗
 Sec: 77.41230  pvAvg: 34.3590  pvTangent: 0.5772 ↗
 Sec: 78.01236  pvAvg: 34.3838  pvTangent: 0.6020 ↗
 Sec: 78.61238  pvAvg: 34.4086  pvTangent: 0.6268 ↗
 Sec: 79.21255  pvAvg: 34.4334  pvTangent: 0.6516 ↗
 Sec: 79.81257  pvAvg: 34.4583  pvTangent: 0.6765 ↗
 Sec: 80.41274  pvAvg: 34.4831  pvTangent: 0.3910 ↘
 Sec: 81.01287  pvAvg: 34.4955  pvTangent: 0.4034 ↗
 Sec: 81.61298  pvAvg: 34.5079  pvTangent: 0.4158 ↗
 Sec: 82.21308  pvAvg: 34.5265  pvTangent: 0.4344 ↗
 Sec: 82.81315  pvAvg: 34.5452  pvTangent: 0.4530 ↗
 Sec: 83.41333  pvAvg: 34.5638  pvTangent: 0.4717 ↗
 Sec: 84.01346  pvAvg: 34.5824  pvTangent: 0.1800 ↘
 Sec: 84.61349  pvAvg: 34.5948  pvTangent: 0.1924 ↗
 Sec: 85.21351  pvAvg: 34.6072  pvTangent: 0.2048 ↗
 Sec: 85.81365  pvAvg: 34.6196  pvTangent: 0.2172 ↗
 Sec: 86.41381  pvAvg: 34.6320  pvTangent: 0.2296 ↗
 Sec: 87.01392  pvAvg: 34.6445  pvTangent: 0.5523 ↗
 Sec: 87.61407  pvAvg: 34.6631  pvTangent: 0.5709 ↗
 Sec: 88.21424  pvAvg: 34.6817  pvTangent: 0.5896 ↗
 Sec: 88.81439  pvAvg: 34.7003  pvTangent: 0.6082 ↗
 Sec: 89.41458  pvAvg: 34.7251  pvTangent: 0.6330 ↗
 Sec: 90.01460  pvAvg: 34.7438  pvTangent: 0.3413 ↘
 Sec: 90.61460  pvAvg: 34.7562  pvTangent: 0.3537 ↗
 Sec: 91.21461  pvAvg: 34.7748  pvTangent: 0.3724 ↗
 Sec: 91.81465  pvAvg: 34.7934  pvTangent: 0.3910 ↗
 Sec: 92.41481  pvAvg: 34.8120  pvTangent: 0.4096 ↗
 Sec: 93.01493  pvAvg: 34.8306  pvTangent: 0.4282 ↗
 Sec: 93.61500  pvAvg: 34.8493  pvTangent: 0.4468 ↗
 Sec: 94.21508  pvAvg: 34.8679  pvTangent: 0.4654 ↗
 Sec: 94.81517  pvAvg: 34.8865  pvTangent: 0.4841 ↗
 Sec: 95.41525  pvAvg: 34.9051  pvTangent: 0.5027 ↗
 Sec: 96.01538  pvAvg: 34.9299  pvTangent: 0.5275 ↗
 Sec: 96.61541  pvAvg: 34.9548  pvTangent: 0.5523 ↗
 Sec: 97.21543  pvAvg: 34.9796  pvTangent: 0.5772 ↗

 Controller Action: directIP
 Tuning Rule: zieglerNicholsPID

 Output Start:    30.00
 Output Step:     50.00
 Sample Sec:      0.60000

 Pv Start:        33.1612
 Pv Max:          37.3673
 Pv Diff:         4.2061

 Process Gain:    0.2103
 Dead Time Sec:   31.80546
 Tau Sec:         150.99879
 Easy to control: Tau/Dead Time = 4.7

 Kp:              0.1262
 Ki:              0.0147
 Kd:              0.0397
```

### Test Comments

- Repeated tests produced reasonably repeatable results.
- Noise and poor resolution of readings did not cause test failure.
- This test repesents a step change of 20 (`outputStep - outputStart`).
- The TCLab was placed open air at room temperature.

