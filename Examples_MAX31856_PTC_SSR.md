# Examples_MAX31856_PTC_SSR



#### ![image](https://user-images.githubusercontent.com/63488701/151895114-a8a487cf-a48c-4f56-b78c-19e9141500c4.png)

## Hardware

- [Arduino Uno](https://store-usa.arduino.cc/products/arduino-uno-rev3/)
- [PTC Heating Plate (110VAC, 140W, 220℃)](https://www.amazon.ca/Constant-Temperature-Heating-Element-Thermostat/dp/B07GTMPW3M)
- [CPC40055ST AC Power Switch](https://www.ixysic.com/home/pdfs.nsf/www/CPC40055ST.pdf/$file/CPC40055ST.pdf)
- [MAX31856 Thermocouple Amp Board](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-max31856-thermocouple-amplifier.pdf)
- [Thermocouple Type-K Glass Braid Insulated](https://media.digikey.com/pdf/Data%20Sheets/Adafruit%20PDFs/270_Web.pdf)

## Circuit Connections

- A series 330Ω resistor was connected from UNO pin 3 to pin 3 of the SSR (LED+)
- SSR Pin 4 (LED-) was connected to GND
- The PTC black wire was connected to AC Neutral
- SSR load pin 2 connected to the PTC red wire
- SSR load pin 1 connected to 120VAC power
- To connect the MAX31856 board, follow instructions [here](https://learn.adafruit.com/adafruit-max31856-thermocouple-amplifier)

## Code Description

### Examples

- [Get_All_Tunings](https://github.com/Dlloydev/sTune/blob/main/examples/MAX31856_PTC_SSR/Get_All_Tunings/Get_All_Tunings.ino)
- [sTune_QuickPID](https://github.com/Dlloydev/sTune/blob/main/examples/MAX31856_PTC_SSR/sTune_QuickPID/sTune_QuickPID.ino)

### Initialize sTune

```c++
sTune tuner = sTune(&Input, &Output, tuner.ZN_PID, tuner.directIP, tuner.printOFF);
```

In this example, sTune is initialized usin the `ZN_PID` tuning method. The inflection point `directIP` test is run and the serial print results is turned off to allow the plotter function to plot the complete sTune test and PID run.

### User Settings

```c++
// user settings
uint32_t settleTimeSec = 10;
uint32_t testTimeSec = 500;
const uint16_t samples = 500;
const float inputSpan = 200;
const float outputSpan = 1000;
float outputStart = 0;
float outputStep = 30;
float tempLimit = 75;
uint8_t debounce = 1;
```

- `settleTimeSec` is used to provide additional settling time prior to starting the test.
- `testTimeSec` at minimum, should be set to one time constant (the time it takes for the input to reach 63% of the max value after a step change of the controller output.
- `samples` is the number of samples used to perform the test. To get an accurate  representation of the reaction curve, the suggested range is 200-500.
- `testTimeSec / samples` determines the sample period
- `inputSpan` represents the maximum operating range of input
- `outputSpan` represents the maximum operating range of output. This also specifies the `softPWM` windowSize, the PID output max limit, the PID sample time and is also used in gain calculations in various tuning methods.
- `outputStart` is the initial control output value which is used for the `settleTimeSec` duration and sample 0
- `outputStep` is the stepped output value used for sample 1 to test completion
- `tempLimit` is used to specify the emergency stop value at which the test aborts (reset) and the output is set to zero
- `debounce` controls several features in the `softPWM()` function.

```c++
// variables
float Input, Output, Setpoint = 50, Kp, Ki, Kd;
```

- These variables are linked to sTune and QuickPID

### void loop()

```c++
void loop() {
  float optimumOutput = tuner.softPwm(relayPin, Input, Output, Setpoint, outputSpan, debounce);

  switch (tuner.Run()) {
    case tuner.sample: // active once per sample during test
      if (!digitalRead(drdyPin)) Input = maxthermo.readThermocoupleTemperature();
      tuner.plotter(Input, Output, Setpoint, 1, 3);
      break;

    case tuner.tunings: // active just once when sTune is done
      tuner.GetAutoTunings(&Kp, &Ki, &Kd); // sketch variables updated by sTune
      myPID.SetOutputLimits(0, outputSpan * 0.1);
      myPID.SetSampleTimeUs(outputSpan * 1000 * 0.4);
      debounce = 0; // switch to SSR optimum cycle mode
      myPID.SetMode(myPID.Control::automatic); // the PID is turned on
      myPID.SetProportionalMode(myPID.pMode::pOnMeas);
      myPID.SetAntiWindupMode(myPID.iAwMode::iAwClamp);
      myPID.SetTunings(Kp, Ki, Kd); // update PID with the new tunings
      break;

    case tuner.runPid: // active once per sample after tunings
      if (!digitalRead(drdyPin)) Input = maxthermo.readThermocoupleTemperature();
      myPID.Compute();
      tuner.plotter(Input, optimumOutput, Setpoint, 1, 3);
      break;
  }
}
```

In the loop(), the `softPWM` function runs continuously and drives a time proportioned output on relayPin 3. The function returns the internal`optimumOutput` signal used for SSRs. This allows plotting and diagnostic use.

The switch case controlled by sTune has 3 main states - `sample`, `tunings` and `runPid`.

### case tuner.sample:

- Active once per sample during sTune inflection or full test. Here, the Input reading is updated and the plotter function is run

### case tuner.tunings:

- active just once when sTune is done

- `tuner.GetAutoTunings`updates the Kp, Ki and Kd sketch variables with the new gains

- `myPID.SetOutputLimits(0, outputSpan * 0.1);` Here, the max limit is set to 10% of the `outputSpan` because this is the minimum output value needed to drive the temperature of the PTC heater to maximum.

- `myPID.SetSampleTimeUs(outputSpan * 1000 * 0.4);` The PID sample time is regulated at 1 second in the `runPid` case. Normally we would use `outputSpan * 1000 - 1` just to convert to µs and ensure that there's a computation at each 1-second sample. In this case, if the `ZN_PID` tuning method is used, we get a plot looking like this:

  ![image](https://user-images.githubusercontent.com/63488701/151908831-b6a17617-eacb-4119-8e79-cf611a0a523e.png)

  Looking at the green `optimumOutput` line, we can see it starting at 0, then stepping to 30 for the `directIP` test, then the PID takes over. There's some input overshoot as per ¼ cycle decay for `ZN_PID`, but the `optimumOutput` mode of the `softPWM` function kicks in to keep the input at setpoint without any drifting due to the resolution difference of the software PWM (1ms) and the ½ cycle AC power control (8.33ms).

  If we use `myPID.SetSampleTimeUs(outputSpan * 1000 * 0.1);`, there's no overshoot, but the response is too slow. After multiple tests, I've found that lowering the pid sample time by 2½ (using `myPID.SetSampleTimeUs(outputSpan * 1000 * 0.4);` would consistently result in a fast response to setpoint without any significant over-shoot or under-shoot.

  ![image](https://user-images.githubusercontent.com/63488701/151911053-12f95c6e-42ff-44a2-9bfc-3a0e4cf78f32.png)

- `debounce = 0;` When debounce is set to 0, software PWM uses SSR optimum cycle mode
- The PID is set to `automatic`, `pOnMeas` and `iAwClamp`. Note that `pOnError` mode isn't used because the output won't react in advance as the input approaches setpoint. Also,`iAwCondition` mode isn't used as it counteracts the beneficial effect of the `optimumOutput` software PWM mode.

### case tuner.runPid:

This case is active once per sample period (1-sec intervals) after tunings. Here, the temperature is read, PID compute is run and the plotter function is run.
