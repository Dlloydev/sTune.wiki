## Step Test 0-50

### Hardware

|                            Board                             |                            Sensor                            |                            Heater                            |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![image](https://user-images.githubusercontent.com/63488701/148284811-44dfea0b-3946-45e7-aab8-04d73a99737c.png)[TCLab (Arduino Leonardo)](http://apmonitor.com/pdc/index.php/Main/ArduinoTemperatureControl) | ![image](https://user-images.githubusercontent.com/63488701/148284389-f9b7d6ba-b14f-490f-a008-04fb329dee6e.png)[TMP36GZ Thermistor](https://apmonitor.com/pdc/index.php/Main/TCLabSensor) | ![image](https://user-images.githubusercontent.com/63488701/148286496-f03fb73f-30fa-4242-a93d-ad23830bf672.png)[TIP31C](https://apmonitor.com/pdc/index.php/Main/TCLabActuator) |

From the TCLab's [benchmark](https://raw.githubusercontent.com/APMonitor/arduino/master/CACE_2020_Preprint.pdf), the dominant time constant (τ ) is 2.9 min. This inflection point step test will attempt to get tuning parameters for a step change of 50 (from PWM duty = 0 to PWM duty = 50). Tested using Arduino 1.8.15 on Windows10, Installed library is sTune 1.0.3.

### Test Code

```c++
#include <sTune.h>

const uint8_t inputPin = 0;
const uint8_t outputPin = 3;

//user settings
const uint32_t testTimeSec = 300;
const float outputStart = 0;
const float outputStep = 50;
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
 Sec: 9.39880  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 8.79874  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 8.19868  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 7.59861  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 6.99855  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 6.39850  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 5.79832  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 5.19820  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 4.59810  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 3.99797  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 3.39780  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 2.79761  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 2.19748  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 1.59730  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 0.99716  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 0.39698  pvInst: 22.3006  Settling  ⤳⤳⤳⤳
 Sec: 0.00000  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 0.60011  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 1.20028  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 1.80036  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 2.40036  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 3.00036  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 3.60038  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 4.20045  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 4.80045  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 5.40046  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 6.00046  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 6.60046  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 7.20049  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 7.80049  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 8.40052  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 9.00061  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 9.60071  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 10.20079  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 10.80091  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 11.40106  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 12.00123  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 12.60123  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 13.20136  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 13.80142  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 14.40146  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 15.00150  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 15.60152  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 16.20163  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 16.80164  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 17.40181  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 18.00194  pvAvg: 22.3006  pvTangent: 0.0000 →
 Sec: 18.60198  pvAvg: 22.3068  pvTangent: 0.0062 ↗
 Sec: 19.20211  pvAvg: 22.3130  pvTangent: 0.0124 ↗
 Sec: 19.80216  pvAvg: 22.3192  pvTangent: 0.0186 ↗
 Sec: 20.40223  pvAvg: 22.3254  pvTangent: 0.0248 ↗
 Sec: 21.00241  pvAvg: 22.3316  pvTangent: 0.0310 ↗
 Sec: 21.60257  pvAvg: 22.3378  pvTangent: 0.0372 ↗
 Sec: 22.20258  pvAvg: 22.3440  pvTangent: 0.0434 ↗
 Sec: 22.80274  pvAvg: 22.3503  pvTangent: 0.0496 ↗
 Sec: 23.40291  pvAvg: 22.3627  pvTangent: 0.0621 ↗
 Sec: 24.00304  pvAvg: 22.3751  pvTangent: 0.0745 ↗
 Sec: 24.60306  pvAvg: 22.3937  pvTangent: 0.0931 ↗
 Sec: 25.20310  pvAvg: 22.4061  pvTangent: 0.1055 ↗
 Sec: 25.80326  pvAvg: 22.4247  pvTangent: 0.1241 ↗
 Sec: 26.40331  pvAvg: 22.4433  pvTangent: 0.1427 ↗
 Sec: 27.00337  pvAvg: 22.4620  pvTangent: 0.1614 ↗
 Sec: 27.60339  pvAvg: 22.4806  pvTangent: 0.1800 ↗
 Sec: 28.20347  pvAvg: 22.4992  pvTangent: 0.1986 ↗
 Sec: 28.80362  pvAvg: 22.5178  pvTangent: 0.2172 ↗
 Sec: 29.40366  pvAvg: 22.5364  pvTangent: 0.2358 ↗
 Sec: 30.00384  pvAvg: 22.5551  pvTangent: 0.2544 ↗
 Sec: 30.60399  pvAvg: 22.5737  pvTangent: 0.2731 ↗
 Sec: 31.20401  pvAvg: 22.5923  pvTangent: 0.2917 ↗
 Sec: 31.80403  pvAvg: 22.6109  pvTangent: 0.3103 ↗
 Sec: 32.40406  pvAvg: 22.6295  pvTangent: 0.3289 ↗
 Sec: 33.00414  pvAvg: 22.6481  pvTangent: 0.3475 ↗
 Sec: 33.60418  pvAvg: 22.6730  pvTangent: 0.3724 ↗
 Sec: 34.20421  pvAvg: 22.7040  pvTangent: 0.4034 ↗
 Sec: 34.80425  pvAvg: 22.7350  pvTangent: 0.4344 ↗
 Sec: 35.40442  pvAvg: 22.7599  pvTangent: 0.4592 ↗
 Sec: 36.00446  pvAvg: 22.7847  pvTangent: 0.4841 ↗
 Sec: 36.60449  pvAvg: 22.8157  pvTangent: 0.5151 ↗
 Sec: 37.20467  pvAvg: 22.8467  pvTangent: 0.5461 ↗
 Sec: 37.80485  pvAvg: 22.8778  pvTangent: 0.5772 ↗
 Sec: 38.40494  pvAvg: 22.9088  pvTangent: 0.6082 ↗
 Sec: 39.00502  pvAvg: 22.9398  pvTangent: 0.6392 ↗
 Sec: 39.60510  pvAvg: 22.9709  pvTangent: 0.6703 ↗
 Sec: 40.20516  pvAvg: 23.0019  pvTangent: 0.7013 ↗
 Sec: 40.80525  pvAvg: 23.0391  pvTangent: 0.7385 ↗
 Sec: 41.40540  pvAvg: 23.0764  pvTangent: 0.7758 ↗
 Sec: 42.00556  pvAvg: 23.1136  pvTangent: 0.8130 ↗
 Sec: 42.60557  pvAvg: 23.1508  pvTangent: 0.8502 ↗
 Sec: 43.20575  pvAvg: 23.1881  pvTangent: 0.8875 ↗
 Sec: 43.80588  pvAvg: 23.2253  pvTangent: 0.9247 ↗
 Sec: 44.40606  pvAvg: 23.2625  pvTangent: 0.9619 ↗
 Sec: 45.00622  pvAvg: 23.3060  pvTangent: 1.0054 ↗
 Sec: 45.60633  pvAvg: 23.3494  pvTangent: 1.0488 ↗
 Sec: 46.20652  pvAvg: 23.3991  pvTangent: 1.0985 ↗
 Sec: 46.80655  pvAvg: 23.4487  pvTangent: 1.1481 ↗
 Sec: 47.40671  pvAvg: 23.4922  pvTangent: 1.1916 ↗
 Sec: 48.00684  pvAvg: 23.5356  pvTangent: 0.9247 ↘
 Sec: 48.60684  pvAvg: 23.5791  pvTangent: 0.9681 ↗
 Sec: 49.20690  pvAvg: 23.6225  pvTangent: 1.0116 ↗
 Sec: 49.80705  pvAvg: 23.6659  pvTangent: 1.0550 ↗
 Sec: 50.40706  pvAvg: 23.7094  pvTangent: 1.0985 ↗
 Sec: 51.00717  pvAvg: 23.7528  pvTangent: 1.1419 ↗
 Sec: 51.60732  pvAvg: 23.7963  pvTangent: 1.1854 ↗
 Sec: 52.20737  pvAvg: 23.8459  pvTangent: 1.2350 ↗
 Sec: 52.80746  pvAvg: 23.8956  pvTangent: 0.9743 ↘
 Sec: 53.40760  pvAvg: 23.9390  pvTangent: 1.0178 ↗
 Sec: 54.00775  pvAvg: 23.9824  pvTangent: 0.7509 ↘
 Sec: 54.60788  pvAvg: 24.0197  pvTangent: 1.0985 ↗
 Sec: 55.20790  pvAvg: 24.0631  pvTangent: 0.8316 ↘
 Sec: 55.80807  pvAvg: 24.1004  pvTangent: 0.8688 ↗
 Sec: 56.40823  pvAvg: 24.1438  pvTangent: 0.9123 ↗
 Sec: 57.00838  pvAvg: 24.1872  pvTangent: 0.9557 ↗
 Sec: 57.60854  pvAvg: 24.2307  pvTangent: 0.9992 ↗
 Sec: 58.20867  pvAvg: 24.2803  pvTangent: 1.0488 ↗
 Sec: 58.80884  pvAvg: 24.3300  pvTangent: 1.0985 ↗
 Sec: 59.40902  pvAvg: 24.3734  pvTangent: 1.1419 ↗
 Sec: 60.00915  pvAvg: 24.4169  pvTangent: 1.1854 ↗
 Sec: 60.60933  pvAvg: 24.4665  pvTangent: 1.2350 ↗
 Sec: 61.20946  pvAvg: 24.5162  pvTangent: 1.2847 ↗
 Sec: 61.80952  pvAvg: 24.5658  pvTangent: 1.3343 ↗
 Sec: 62.40956  pvAvg: 24.6155  pvTangent: 1.3839 ↗
 Sec: 63.00959  pvAvg: 24.6651  pvTangent: 1.1233 ↘
 Sec: 63.60976  pvAvg: 24.7148  pvTangent: 0.8626 ↘
 Sec: 64.20986  pvAvg: 24.7582  pvTangent: 0.9061 ↗
 Sec: 64.80993  pvAvg: 24.8016  pvTangent: 1.2598 ↗
 Sec: 65.40993  pvAvg: 24.8513  pvTangent: 1.3095 ↗
 Sec: 66.00999  pvAvg: 24.9009  pvTangent: 1.0488 ↘
 Sec: 66.61011  pvAvg: 24.9444  pvTangent: 1.0923 ↗
 Sec: 67.21018  pvAvg: 24.9940  pvTangent: 1.1419 ↗
 Sec: 67.81024  pvAvg: 25.0437  pvTangent: 1.1916 ↗
 Sec: 68.41038  pvAvg: 25.0933  pvTangent: 1.2412 ↗
 Sec: 69.01050  pvAvg: 25.1430  pvTangent: 1.2909 ↗
 Sec: 69.61061  pvAvg: 25.1926  pvTangent: 1.3405 ↗
 Sec: 70.21064  pvAvg: 25.2423  pvTangent: 1.0799 ↘
 Sec: 70.81067  pvAvg: 25.2919  pvTangent: 1.1295 ↗
 Sec: 71.41082  pvAvg: 25.3416  pvTangent: 1.1791 ↗
 Sec: 72.01100  pvAvg: 25.3912  pvTangent: 1.2288 ↗
 Sec: 72.61100  pvAvg: 25.4409  pvTangent: 1.2784 ↗
 Sec: 73.21118  pvAvg: 25.4905  pvTangent: 1.3281 ↗
 Sec: 73.81132  pvAvg: 25.5402  pvTangent: 1.3777 ↗
 Sec: 74.41146  pvAvg: 25.5960  pvTangent: 1.1233 ↘
 Sec: 75.01148  pvAvg: 25.6457  pvTangent: 1.1729 ↗
 Sec: 75.61155  pvAvg: 25.6953  pvTangent: 0.9123 ↘
 Sec: 76.21159  pvAvg: 25.7388  pvTangent: 0.9557 ↗
 Sec: 76.81165  pvAvg: 25.7822  pvTangent: 1.3095 ↗
 Sec: 77.41179  pvAvg: 25.8381  pvTangent: 1.3653 ↗
 Sec: 78.01197  pvAvg: 25.8939  pvTangent: 1.1109 ↘
 Sec: 78.61212  pvAvg: 25.9374  pvTangent: 1.1543 ↗
 Sec: 79.21231  pvAvg: 25.9870  pvTangent: 1.2040 ↗
 Sec: 79.81240  pvAvg: 26.0366  pvTangent: 1.2536 ↗

 Controller Action: directIP
 Tuning Rule: zieglerNicholsPID

 Output Start:    0.00
 Output Step:     50.00
 Sample Sec:      0.60000

 Pv Start:        22.3006
 Pv Max:          30.5670
 Pv Diff:         8.2664

 Process Gain:    0.1653
 Dead Time Sec:   21.00241
 Tau Sec:         154.60511
 Easy to control: Tau/Dead Time = 7.4

 Kp:              0.0992
 Ki:              0.0113
 Kd:              0.0320
```

### Test Comments

- Repeated tests produced reasonably repeatable results.
- Noise and poor resolution of readings did not cause test failure.
- This test repesents 50⁄255 (19.6%) change in output.
- The TCLab was placed open air at room temperature.

