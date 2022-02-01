The `printPidTuner` function provides some control over when and how to display results on the serial plotter.

```c++
void printPidTuner(uint8_t everyNth);
```

- `setpoint` parameter sets the setpoint value for the plotter

- `everyNth` will print every n samples, which compresses the x-axis in order to completely view the full test.

- The`average` parameter when set `true` will print the average of the input values from the buffer. When `false`, the instantaneous input values are used.


![image](https://user-images.githubusercontent.com/63488701/149662564-10815dfe-1790-4bdd-b220-81defddd102f.png)
