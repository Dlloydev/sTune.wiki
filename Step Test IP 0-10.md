## Step Test 0-10

### Hardware

|                            Board                             |                            Sensor                            |                            Heater                            |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![image](https://user-images.githubusercontent.com/63488701/148284811-44dfea0b-3946-45e7-aab8-04d73a99737c.png)[TCLab (Arduino Leonardo)](http://apmonitor.com/pdc/index.php/Main/ArduinoTemperatureControl) | ![image](https://user-images.githubusercontent.com/63488701/148284389-f9b7d6ba-b14f-490f-a008-04fb329dee6e.png)[TMP36GZ Thermistor](https://apmonitor.com/pdc/index.php/Main/TCLabSensor) | ![image](https://user-images.githubusercontent.com/63488701/148286496-f03fb73f-30fa-4242-a93d-ad23830bf672.png)[TIP31C](https://apmonitor.com/pdc/index.php/Main/TCLabActuator) |

From the TCLab's [benchmark](https://raw.githubusercontent.com/APMonitor/arduino/master/CACE_2020_Preprint.pdf), the dominant time constant (τ ) is 2.9 min. This inflection point step test will attempt to get tuning parameters for a step change of 10 (from PWM duty = 0 to PWM duty = 10). Tested using Arduino 1.8.15 on Windows10, Installed librariy is sTune 1.0.3.

### Test Code

```c++
#include <sTune.h>

const uint8_t inputPin = 0;
const uint8_t outputPin = 3;

//user settings
const uint32_t testTimeSec = 300;
const float outputStart = 0;
const float outputStep = 10;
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
 Sec: 9.99890  pvInst: 0.0000  Settling  ⤳⤳⤳⤳
 Sec: 9.39882  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 8.79878  pvInst: 23.5418  Settling  ⤳⤳⤳⤳
 Sec: 8.19869  pvInst: 23.5418  Settling  ⤳⤳⤳⤳
 Sec: 7.59860  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 6.99855  pvInst: 23.5418  Settling  ⤳⤳⤳⤳
 Sec: 6.39848  pvInst: 23.5418  Settling  ⤳⤳⤳⤳
 Sec: 5.79830  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 5.19814  pvInst: 23.5418  Settling  ⤳⤳⤳⤳
 Sec: 4.59800  pvInst: 23.5418  Settling  ⤳⤳⤳⤳
 Sec: 3.99781  pvInst: 23.5418  Settling  ⤳⤳⤳⤳
 Sec: 3.39763  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 2.79756  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 2.19755  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 1.59740  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 0.99729  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 0.39716  pvInst: 23.2315  Settling  ⤳⤳⤳⤳
 Sec: 0.00000  pvAvg: 23.2315  pvTangent: 0.0000 →
 Sec: 0.60018  pvAvg: 23.2315  pvTangent: 0.0000 →
 Sec: 1.20030  pvAvg: 23.2315  pvTangent: 0.0000 →
 Sec: 1.80041  pvAvg: 23.2377  pvTangent: 0.0062 ↗
 Sec: 2.40048  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 3.00050  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 3.60054  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 4.20063  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 4.80065  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 5.40071  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 6.00078  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 6.60086  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 7.20103  pvAvg: 23.2377  pvTangent: 0.0062 →
 Sec: 7.80118  pvAvg: 23.2439  pvTangent: 0.0124 ↗
 Sec: 8.40130  pvAvg: 23.2439  pvTangent: 0.0124 →
 Sec: 9.00133  pvAvg: 23.2439  pvTangent: 0.0124 →
 Sec: 9.60134  pvAvg: 23.2439  pvTangent: 0.0124 →
 Sec: 10.20149  pvAvg: 23.2439  pvTangent: 0.0124 →
 Sec: 10.80166  pvAvg: 23.2439  pvTangent: 0.0124 →
 Sec: 11.40170  pvAvg: 23.2439  pvTangent: 0.0124 →
 Sec: 12.00179  pvAvg: 23.2439  pvTangent: 0.0124 →
 Sec: 12.60197  pvAvg: 23.2501  pvTangent: 0.0186 ↗
 Sec: 13.20204  pvAvg: 23.2563  pvTangent: 0.0248 ↗
 Sec: 13.80222  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 14.40225  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 15.00239  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 15.60250  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 16.20251  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 16.80255  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 17.40265  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 18.00267  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 18.60277  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 19.20277  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 19.80278  pvAvg: 23.2563  pvTangent: 0.0248 →
 Sec: 20.40296  pvAvg: 23.2625  pvTangent: 0.0310 ↗
 Sec: 21.00301  pvAvg: 23.2625  pvTangent: 0.0310 →
 Sec: 21.60318  pvAvg: 23.2625  pvTangent: 0.0310 →
 Sec: 22.20318  pvAvg: 23.2625  pvTangent: 0.0310 →
 Sec: 22.80336  pvAvg: 23.2625  pvTangent: 0.0310 →
 Sec: 23.40354  pvAvg: 23.2687  pvTangent: 0.0372 ↗
 Sec: 24.00354  pvAvg: 23.2750  pvTangent: 0.0434 ↗
 Sec: 24.60355  pvAvg: 23.2812  pvTangent: 0.0496 ↗
 Sec: 25.20358  pvAvg: 23.2874  pvTangent: 0.0559 ↗
 Sec: 25.80374  pvAvg: 23.2936  pvTangent: 0.0621 ↗
 Sec: 26.40374  pvAvg: 23.2998  pvTangent: 0.0683 ↗
 Sec: 27.00392  pvAvg: 23.3060  pvTangent: 0.0745 ↗
 Sec: 27.60393  pvAvg: 23.3122  pvTangent: 0.0807 ↗
 Sec: 28.20394  pvAvg: 23.3184  pvTangent: 0.0869 ↗
 Sec: 28.80398  pvAvg: 23.3246  pvTangent: 0.0931 ↗
 Sec: 29.40398  pvAvg: 23.3308  pvTangent: 0.0993 ↗
 Sec: 30.00399  pvAvg: 23.3370  pvTangent: 0.1055 ↗
 Sec: 30.60418  pvAvg: 23.3432  pvTangent: 0.1117 ↗
 Sec: 31.20421  pvAvg: 23.3494  pvTangent: -0.1924 ↘
 Sec: 31.80424  pvAvg: 23.3494  pvTangent: 0.1179 ↗
 Sec: 32.40425  pvAvg: 23.3556  pvTangent: 0.1241 ↗
 Sec: 33.00443  pvAvg: 23.3618  pvTangent: 0.1303 ↗
 Sec: 33.60445  pvAvg: 23.3680  pvTangent: 0.1365 ↗
 Sec: 34.20446  pvAvg: 23.3743  pvTangent: 0.1427 ↗
 Sec: 34.80451  pvAvg: 23.3805  pvTangent: 0.1489 ↗
 Sec: 35.40458  pvAvg: 23.3867  pvTangent: 0.1552 ↗
 Sec: 36.00463  pvAvg: 23.3929  pvTangent: 0.1614 ↗
 Sec: 36.60463  pvAvg: 23.3991  pvTangent: 0.1676 ↗
 Sec: 37.20467  pvAvg: 23.4053  pvTangent: -0.1365 ↘
 Sec: 37.80471  pvAvg: 23.4053  pvTangent: 0.1738 ↗
 Sec: 38.40488  pvAvg: 23.4115  pvTangent: 0.1800 ↗
 Sec: 39.00488  pvAvg: 23.4177  pvTangent: 0.1862 ↗
 Sec: 39.60488  pvAvg: 23.4239  pvTangent: 0.1924 ↗
 Sec: 40.20494  pvAvg: 23.4301  pvTangent: 0.1986 ↗
 Sec: 40.80501  pvAvg: 23.4363  pvTangent: 0.2048 ↗
 Sec: 41.40501  pvAvg: 23.4425  pvTangent: 0.2110 ↗
 Sec: 42.00502  pvAvg: 23.4487  pvTangent: -0.0931 ↘
 Sec: 42.60508  pvAvg: 23.4487  pvTangent: -0.0931 →
 Sec: 43.20511  pvAvg: 23.4487  pvTangent: 0.2172 ↗
 Sec: 43.80530  pvAvg: 23.4611  pvTangent: 0.2296 ↗
 Sec: 44.40548  pvAvg: 23.4673  pvTangent: 0.2358 ↗
 Sec: 45.00566  pvAvg: 23.4735  pvTangent: 0.2420 ↗
 Sec: 45.60566  pvAvg: 23.4798  pvTangent: 0.2482 ↗
 Sec: 46.20585  pvAvg: 23.4860  pvTangent: 0.2544 ↗
 Sec: 46.80603  pvAvg: 23.4922  pvTangent: 0.2607 ↗
 Sec: 47.40604  pvAvg: 23.5046  pvTangent: 0.2731 ↗
 Sec: 48.00605  pvAvg: 23.5170  pvTangent: 0.2855 ↗
 Sec: 48.60606  pvAvg: 23.5232  pvTangent: 0.2917 ↗
 Sec: 49.20608  pvAvg: 23.5356  pvTangent: 0.3041 ↗
 Sec: 49.80625  pvAvg: 23.5480  pvTangent: 0.0062 ↘
 Sec: 50.40642  pvAvg: 23.5542  pvTangent: 0.3227 ↗
 Sec: 51.00643  pvAvg: 23.5666  pvTangent: 0.3351 ↗
 Sec: 51.60662  pvAvg: 23.5791  pvTangent: 0.3475 ↗
 Sec: 52.20674  pvAvg: 23.5915  pvTangent: 0.3600 ↗
 Sec: 52.80691  pvAvg: 23.6039  pvTangent: 0.0621 ↘
 Sec: 53.40694  pvAvg: 23.6101  pvTangent: 0.0683 ↗
 Sec: 54.00711  pvAvg: 23.6163  pvTangent: 0.0745 ↗
 Sec: 54.60713  pvAvg: 23.6225  pvTangent: 0.0807 ↗
 Sec: 55.20727  pvAvg: 23.6287  pvTangent: 0.0869 ↗
 Sec: 55.80741  pvAvg: 23.6349  pvTangent: 0.0931 ↗
 Sec: 56.40755  pvAvg: 23.6411  pvTangent: 0.0993 ↗
 Sec: 57.00758  pvAvg: 23.6473  pvTangent: 0.1055 ↗
 Sec: 57.60771  pvAvg: 23.6535  pvTangent: 0.1117 ↗
 Sec: 58.20785  pvAvg: 23.6659  pvTangent: 0.1241 ↗
 Sec: 58.80788  pvAvg: 23.6721  pvTangent: 0.1303 ↗
 Sec: 59.40794  pvAvg: 23.6784  pvTangent: 0.1365 ↗
 Sec: 60.00809  pvAvg: 23.6846  pvTangent: 0.1427 ↗
 Sec: 60.60821  pvAvg: 23.6908  pvTangent: 0.1489 ↗
 Sec: 61.20834  pvAvg: 23.6970  pvTangent: 0.1552 ↗
 Sec: 61.80840  pvAvg: 23.7032  pvTangent: 0.1614 ↗
 Sec: 62.40849  pvAvg: 23.7094  pvTangent: 0.1676 ↗
 Sec: 63.00866  pvAvg: 23.7156  pvTangent: 0.1738 ↗
 Sec: 63.60883  pvAvg: 23.7218  pvTangent: 0.1800 ↗
 Sec: 64.20884  pvAvg: 23.7280  pvTangent: 0.1862 ↗
 Sec: 64.80895  pvAvg: 23.7342  pvTangent: 0.1924 ↗
 Sec: 65.40907  pvAvg: 23.7404  pvTangent: 0.1986 ↗
 Sec: 66.00925  pvAvg: 23.7466  pvTangent: 0.2048 ↗
 Sec: 66.60926  pvAvg: 23.7590  pvTangent: 0.2172 ↗
 Sec: 67.20938  pvAvg: 23.7714  pvTangent: 0.2296 ↗
 Sec: 67.80944  pvAvg: 23.7839  pvTangent: 0.2420 ↗
 Sec: 68.40945  pvAvg: 23.7963  pvTangent: 0.2544 ↗
 Sec: 69.00959  pvAvg: 23.8087  pvTangent: 0.2669 ↗
 Sec: 69.60973  pvAvg: 23.8211  pvTangent: 0.2793 ↗

 Controller Action: directIP
 Tuning Rule: zieglerNicholsPID

 Output Start:    0.00
 Output Step:     10.00
 Sample Sec:      0.60000

 Pv Start:        23.2315
 Pv Max:          25.1394
 Pv Diff:         1.9079

 Process Gain:    0.1908
 Dead Time Sec:   22.80336
 Tau Sec:         133.02841
 Easy to control: Tau/Dead Time = 5.8

 Kp:              0.1145
 Ki:              0.0151
 Kd:              0.0317
```

### Test Comments

- Repeated tests produced reasonably repeatable results.
- Noise and poor resolution of readings did not cause test failure.
- This test repesents 10⁄255 (3.9%) change in output.
- The TCLab was placed open air at room temperature.

