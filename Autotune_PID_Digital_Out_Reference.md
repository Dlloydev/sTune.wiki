## [Autotune_PID_Digital_Out Example](https://github.com/Dlloydev/sTune/blob/main/examples/Autotune_PID_Digital_Out)

This example demonstrates autotuning a PID that's controlling a digital output pin.  The PID's output value is used for time proportioning control of the digital output, sometimes referred to as software PWM.

#### Test Setup

##### Sample Interval

```c++
uint32_t testTimeSec = 600;     // testTimeSec / samples = sample interval
const uint16_t samples = 300;   // recommend 200 to 600   
```

The `samples` constant determines the internal circular buffer size. This will be at 10% of the samples value, so its recommended not to go above 600 as this will consume extra memory without significant benefit. Ensuring the minimum value for samples is at least 200 will help ensure accurate tracking and test results.

The  `testTimeSec` variable can be used to adjust the sample interval. In the example above, the sample interval is 2 seconds.

##### Settle Time

The `settleTimeSec` variable is used to allow enough time for the input to settle. It can be set to zero if the input has already settled, but if performing multiple step tests or starting from an output greater than 0, then  `settleTimeSec` should be at least several time constants of your process.

##### Span Settings

The `inputSpan` and `outputSpan` values are used in the process gain calculation for the `NoOvershoot_PID` and `NoOvershoot_PI`  tuning methods.

They're also used for the time proportioning (window size) settings. Here, the `minSpan` constant creates a deadband boundary in milliseconds on each side of the time proportioning window's upper limit. For example, if the `outputSpan` is 2000 ms and `minSpan` is 50 ms for mechanical relay control, then the relay will not change state for output values of 1951 to 2000 or 0 to 49. The   `minSpan` ensures adequate operating time for the relay contacts to switch reliably.  `minSpan` can be set to 0 for MOSFET, transistor or most SSR control applications.

The `outputSpan` essentially sets the software (slow) PWM frequency. Recommended range is 250ms (4Hz) to 5000ms (0.2Hz). This is referred to as `windowSize` in PID_v1.

##### Step Settings 

`outputStart` is the initial control output value which is used for the first 12 samples. `outputStep` is the stepped output value used for sample 13 to test completion.

##### Initializing the PID Output

The `clearPidOutput` variable is set `false` for "on the fly" autotune testing and PID control or set `true` to have the PID controller start at 0 output.

##### Plot Using Autotune Digital Output Example

![image](https://user-images.githubusercontent.com/63488701/149646892-0c5201fd-2816-4c51-8cef-e8cffb97cb22.png)


