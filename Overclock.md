# Overclock & Performance

PiMonitorBot can check the current CPU and GPU overclock settings.

- CPU frequency: Retrieved via `vcgencmd measure_clock arm`
- GPU frequency: Retrieved via `vcgencmd measure_clock core`
- Ensure temperatures are safe when overclocking
