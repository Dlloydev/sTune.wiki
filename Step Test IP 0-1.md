## Step Test 0-1

## Hardware

|                            Board                             |                            Sensor                            |                            Heater                            |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![image](https://user-images.githubusercontent.com/63488701/148284811-44dfea0b-3946-45e7-aab8-04d73a99737c.png)[TCLab (Arduino Leonardo)](http://apmonitor.com/pdc/index.php/Main/ArduinoTemperatureControl) | ![image](https://user-images.githubusercontent.com/63488701/148284389-f9b7d6ba-b14f-490f-a008-04fb329dee6e.png)[TMP36GZ Thermistor](https://apmonitor.com/pdc/index.php/Main/TCLabSensor) | ![image](https://user-images.githubusercontent.com/63488701/148286496-f03fb73f-30fa-4242-a93d-ad23830bf672.png)[TIP31C](https://apmonitor.com/pdc/index.php/Main/TCLabActuator) |

From the TCLab's [benchmark](https://raw.githubusercontent.com/APMonitor/arduino/master/CACE_2020_Preprint.pdf), the dominant time constant (τ ) is 2.9 min. This minimum inflection point step test will attempt to get tuning parameters for a step change of 1 (from PWM duty = 0 to PWM duty = 1). Tested using Arduino 1.8.15 on Windows10, Installed library is sTune 1.0.3.

### Test Code

```c++
#include <sTune.h>

const uint8_t inputPin = 0;
const uint8_t outputPin = 3;

//user settings
const uint32_t testTimeSec = 300;
const float outputStart = 0;
const float outputStep = 1;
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
 Sec: 11.39888  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 10.79880  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 10.19880  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 9.59861  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 8.99847  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 8.39836  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 7.79821  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 7.19810  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 6.59796  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 5.99792  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 5.39791  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 4.79786  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 4.19778  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 3.59774  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 2.99772  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 2.39766  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 1.79761  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 1.19758  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 0.59749  pvInst: 21.6800  Settling  ⤳⤳⤳⤳
 Sec: 0.00000  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 0.60009  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 1.20010  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 1.80017  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 2.40026  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 3.00043  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 3.60061  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 4.20067  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 4.80083  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 5.40084  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 6.00100  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 6.60118  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 7.20126  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 7.80135  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 8.40146  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 9.00154  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 9.60163  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 10.20179  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 10.80188  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 11.40206  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 12.00221  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 12.60238  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 13.20256  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 13.80272  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 14.40283  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 15.00292  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 15.60302  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 16.20302  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 16.80318  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 17.40321  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 18.00338  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 18.60349  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 19.20356  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 19.80358  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 20.40362  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 21.00365  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 21.60373  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 22.20381  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 22.80392  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 23.40402  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 24.00413  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 24.60422  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 25.20428  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 25.80438  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 26.40447  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 27.00456  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 27.60459  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 28.20471  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 28.80475  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 29.40485  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 30.00490  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 30.60498  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 31.20505  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 31.80515  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 32.40524  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 33.00539  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 33.60549  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 34.20553  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 34.80565  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 35.40575  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 36.00576  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 36.60582  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 37.20592  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 37.80601  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 38.40613  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 39.00628  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 39.60641  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 40.20650  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 40.80661  pvAvg: 21.6800  pvTangent: 0.0000 →
 Sec: 41.40671  pvAvg: 21.6862  pvTangent: 0.0062 ↗
 Sec: 42.00681  pvAvg: 21.6862  pvTangent: 0.0062 →
 Sec: 42.60691  pvAvg: 21.6862  pvTangent: 0.0062 →
 Sec: 43.20702  pvAvg: 21.6924  pvTangent: 0.0124 ↗
 Sec: 43.80720  pvAvg: 21.6924  pvTangent: 0.0124 →
 Sec: 44.40737  pvAvg: 21.6924  pvTangent: 0.0124 →
 Sec: 45.00754  pvAvg: 21.6924  pvTangent: 0.0124 →
 Sec: 45.60768  pvAvg: 21.6924  pvTangent: 0.0124 →
 Sec: 46.20781  pvAvg: 21.6924  pvTangent: 0.0124 →
 Sec: 46.80797  pvAvg: 21.6924  pvTangent: 0.0124 →
 Sec: 47.40812  pvAvg: 21.6986  pvTangent: 0.0186 ↗
 Sec: 48.00830  pvAvg: 21.6986  pvTangent: 0.0186 →
 Sec: 48.60845  pvAvg: 21.6986  pvTangent: 0.0186 →
 Sec: 49.20863  pvAvg: 21.6986  pvTangent: 0.0186 →
 Sec: 49.80881  pvAvg: 21.6986  pvTangent: 0.0186 →
 Sec: 50.40898  pvAvg: 21.7048  pvTangent: 0.0248 ↗
 Sec: 51.00901  pvAvg: 21.7110  pvTangent: 0.0310 ↗
 Sec: 51.60904  pvAvg: 21.7110  pvTangent: 0.0310 →
 Sec: 52.20922  pvAvg: 21.7110  pvTangent: 0.0310 →
 Sec: 52.80927  pvAvg: 21.7172  pvTangent: 0.0372 ↗
 Sec: 53.40933  pvAvg: 21.7234  pvTangent: 0.0434 ↗
 Sec: 54.00940  pvAvg: 21.7296  pvTangent: 0.0496 ↗
 Sec: 54.60950  pvAvg: 21.7359  pvTangent: 0.0559 ↗
 Sec: 55.20954  pvAvg: 21.7421  pvTangent: 0.0621 ↗
 Sec: 55.80957  pvAvg: 21.7483  pvTangent: 0.0683 ↗
 Sec: 56.40963  pvAvg: 21.7545  pvTangent: 0.0745 ↗
 Sec: 57.00967  pvAvg: 21.7607  pvTangent: 0.0807 ↗
 Sec: 57.60972  pvAvg: 21.7669  pvTangent: 0.0869 ↗
 Sec: 58.20981  pvAvg: 21.7731  pvTangent: 0.0931 ↗
 Sec: 58.80989  pvAvg: 21.7793  pvTangent: 0.0993 ↗
 Sec: 59.40993  pvAvg: 21.7855  pvTangent: 0.1055 ↗
 Sec: 60.01000  pvAvg: 21.7917  pvTangent: 0.1117 ↗
 Sec: 60.61004  pvAvg: 21.7979  pvTangent: 0.1179 ↗
 Sec: 61.21013  pvAvg: 21.8041  pvTangent: 0.1241 ↗
 Sec: 61.81020  pvAvg: 21.8103  pvTangent: 0.1303 ↗
 Sec: 62.41020  pvAvg: 21.8165  pvTangent: 0.1365 ↗
 Sec: 63.01029  pvAvg: 21.8227  pvTangent: 0.1427 ↗
 Sec: 63.61035  pvAvg: 21.8289  pvTangent: 0.1489 ↗
 Sec: 64.21045  pvAvg: 21.8352  pvTangent: 0.1552 ↗
 Sec: 64.81056  pvAvg: 21.8414  pvTangent: 0.1614 ↗
 Sec: 65.41062  pvAvg: 21.8476  pvTangent: 0.1676 ↗
 Sec: 66.01065  pvAvg: 21.8538  pvTangent: 0.1738 ↗
 Sec: 66.61070  pvAvg: 21.8600  pvTangent: 0.1800 ↗
 Sec: 67.21072  pvAvg: 21.8662  pvTangent: 0.1862 ↗
 Sec: 67.81081  pvAvg: 21.8724  pvTangent: 0.1924 ↗
 Sec: 68.41091  pvAvg: 21.8786  pvTangent: 0.1986 ↗
 Sec: 69.01098  pvAvg: 21.8848  pvTangent: 0.2048 ↗
 Sec: 69.61101  pvAvg: 21.8910  pvTangent: 0.2110 ↗
 Sec: 70.21118  pvAvg: 21.8972  pvTangent: 0.2172 ↗
 Sec: 70.81125  pvAvg: 21.9034  pvTangent: -0.0869 ↘
 Sec: 71.41129  pvAvg: 21.9034  pvTangent: 0.2234 ↗
 Sec: 72.01132  pvAvg: 21.9096  pvTangent: 0.2296 ↗
 Sec: 72.61139  pvAvg: 21.9158  pvTangent: -0.0745 ↘
 Sec: 73.21145  pvAvg: 21.9158  pvTangent: 0.2358 ↗
 Sec: 73.81154  pvAvg: 21.9220  pvTangent: 0.2420 ↗
 Sec: 74.41162  pvAvg: 21.9282  pvTangent: 0.2482 ↗
 Sec: 75.01170  pvAvg: 21.9344  pvTangent: 0.2544 ↗
 Sec: 75.61181  pvAvg: 21.9407  pvTangent: 0.2607 ↗
 Sec: 76.21191  pvAvg: 21.9469  pvTangent: 0.2669 ↗
 Sec: 76.81199  pvAvg: 21.9531  pvTangent: -0.0372 ↘
 Sec: 77.41209  pvAvg: 21.9531  pvTangent: 0.2731 ↗
 Sec: 78.01217  pvAvg: 21.9593  pvTangent: 0.2793 ↗
 Sec: 78.61228  pvAvg: 21.9655  pvTangent: 0.2855 ↗
 Sec: 79.21237  pvAvg: 21.9717  pvTangent: 0.2917 ↗
 Sec: 79.81246  pvAvg: 21.9779  pvTangent: -0.0124 ↘
 Sec: 80.41255  pvAvg: 21.9779  pvTangent: -0.0124 →
 Sec: 81.01264  pvAvg: 21.9779  pvTangent: 0.2979 ↗
 Sec: 81.61271  pvAvg: 21.9841  pvTangent: 0.3041 ↗
 Sec: 82.21280  pvAvg: 21.9903  pvTangent: 0.0000 ↘
 Sec: 82.81283  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 83.41287  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 84.01291  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 84.61293  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 85.21310  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 85.81313  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 86.41315  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 87.01318  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 87.61321  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 88.21323  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 88.81326  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 89.41330  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 90.01332  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 90.61331  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 91.21334  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 91.81339  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 92.41342  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 93.01345  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 93.61348  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 94.21350  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 94.81353  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 95.41355  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 96.01359  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 96.61361  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 97.21363  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 97.81364  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 98.41370  pvAvg: 21.9903  pvTangent: 0.0000 →
 Sec: 99.01388  pvAvg: 21.9965  pvTangent: 0.0062 ↗
 Sec: 99.61393  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 100.21399  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 100.81407  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 101.41416  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 102.01432  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 102.61437  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 103.21443  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 103.81452  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 104.41461  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 105.01471  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 105.61479  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 106.21488  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 106.81499  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 107.41507  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 108.01517  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 108.61525  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 109.21535  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 109.81544  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 110.41548  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 111.01557  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 111.61565  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 112.21575  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 112.81585  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 113.41595  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 114.01604  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 114.61611  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 115.21621  pvAvg: 21.9965  pvTangent: 0.0062 →
 Sec: 115.81630  pvAvg: 21.9965  pvTangent: 0.0062 →

 Controller Action: directIP
 Tuning Rule: zieglerNicholsPID

 Output Start:    0.00
 Output Step:     1.00
 Sample Sec:      0.60000

 Pv Start:        21.6800
 Pv Max:          23.2918
 Pv Diff:         1.6118

 Process Gain:    1.6118
 Dead Time Sec:   52.20922
 Tau Sec:         103.62255
 Easy to control: Tau/Dead Time = 2.0

 Kp:              0.9671
 Ki:              0.1643
 Kd:              0.2088
```

### Test Comments

- Repeated tests produced reasonably repeatable results.
- Noise and poor resolution of readings did not cause test failure.
- Results would be impractical to use for such a small step change, but this demonstrates that tuning results can be obtained for 1⁄255 (0.39%) change in output.
- The TCLab was placed in a plastic food "climatic chamber" while performing the test. ![image](https://user-images.githubusercontent.com/63488701/148305397-d634af2a-53c0-40b0-879f-12b220076b54.png)

