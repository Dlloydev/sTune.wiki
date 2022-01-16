- [Example](https://github.com/Dlloydev/sTune/blob/main/examples/Autotune_Plotter/Autotune_Plotter.ino)

---

The plotter function provides some control over when and how to display results on the serial plotter.

```c++
 void plotter(float setpoint, float outputScale = 0.5, uint8_t everyNth = 5, bool average = false);
```

- `setpoint` parameter sets the setpoint value for the plotter
- `outputScale`  is used to shrink or expand the output range so that can displayed without adversely affecting the y-axis auto scaling. For example, `outputScale = 0.5` will vertically shrink the output trace by 50%
- `everyNth` will plot every n samples, which compresses the x-axis in order to completely view the full test.
-   The`average` parameter when set `true` will print the average of the input values from the buffer. When `false`, the instantaneous input values are used.

![image](https://user-images.githubusercontent.com/63488701/149662564-10815dfe-1790-4bdd-b220-81defddd102f.png)
