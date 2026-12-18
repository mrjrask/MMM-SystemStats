# MMM-SystemStats

A MagicMirror module that displays CPU usage, load averages, CPU temperature, memory usage, disk capacity, fan speed, and ping latency in real time.

The CPU usage line includes the 1-, 5-, and 15-minute load averages, separated from the usage percentage by a gap (for example, `CPU Usage: 23%    Load: 0.42 / 0.38 / 0.31`). Load values update with CPU usage and display two decimal places.

## Config Example

```js
{
  module: "MMM-SystemStats",
  position: "top_right",
  config: {
    cpuUpdateInterval: 1000,
    ramUpdateInterval: 10000,
    diskUpdateInterval: 60000,

    cpuTempPath: "/sys/class/thermal/thermal_zone0/temp",
    diskMount: "/",

    fanUpdateInterval: 10000,
    fanHwmonPath: "",

    showCpuUsage: true,
    showCpuTempC: true,
    showCpuTempF: true,
    showRamUsage: true,
    showDiskUsage: true,
    showFanSpeed: true,
    showPing: true,

    pingHost: "1.1.1.1",
    pingCount: 1,
    pingIntervalMin: 10,
    pingIntervalMax: 30
  }
}
```

## Configuration Options

| Option | Default | Description |
| --- | --- | --- |
| `cpuUpdateInterval` | `1000` | CPU usage and CPU temperature polling interval in milliseconds. Values below `500` are raised to `500`. |
| `ramUpdateInterval` | `10000` | RAM polling interval in milliseconds. Values below `1000` are raised to `1000`. |
| `diskUpdateInterval` | `60000` | Disk polling interval in milliseconds. Values below `10000` are raised to `10000`. |
| `cpuTempPath` | `"/sys/class/thermal/thermal_zone0/temp"` | Preferred Linux temperature sensor path. If unavailable, the helper falls back to `/sys/class/hwmon` discovery. |
| `diskMount` | `"/"` | Filesystem path to inspect with `df`, such as `/`, `/home`, or an external drive mount. |
| `fanUpdateInterval` | `10000` | Fan tachometer polling interval in milliseconds. Values below `1000` are raised to `1000`. |
| `fanHwmonPath` | `""` | Optional explicit `/sys/class/hwmon/.../fan*_input` path. When empty, the helper tries to discover a fan input automatically. |
| `showCpuUsage` | `true` | Show or hide CPU usage and load averages. |
| `showCpuTempC` | `true` | Show or hide CPU temperature in Celsius. |
| `showCpuTempF` | `true` | Show or hide CPU temperature in Fahrenheit. |
| `tempThresholds` | see below | Temperatures (°C) at which the CPU temperature color changes. |
| `showRamUsage` | `true` | Show or hide RAM usage. |
| `showDiskUsage` | `true` | Show or hide disk usage. |
| `showFanSpeed` | `true` | Show or hide fan speed when a fan tachometer can be read. |
| `showPing` | `true` | Show or hide ping latency and enable or disable ping polling. |
| `pingHost` | `"1.1.1.1"` | Hostname, IPv4 address, or IPv6 literal used for latency checks. Empty values fall back to `8.8.8.8`. |
| `pingCount` | `1` | Number of pings to send for each sample. When greater than `1`, the displayed value is the average. |
| `pingIntervalMin` | `10` | Minimum randomized ping interval in seconds. Values below `1` are raised to `1`. |
| `pingIntervalMax` | `30` | Maximum randomized ping interval in seconds. Values below `pingIntervalMin` are raised to the minimum. |

## Platform Notes

- CPU usage is read from `/proc/stat`, so it is intended for Linux systems.
- CPU temperature is usually read from `/sys/class/thermal/thermal_zone0/temp`; the module can also discover `temp*_input` files under `/sys/class/hwmon`.
- Fan telemetry is hardware-dependent and works only when a readable `fan*_input` tachometer file is available.
- Disk usage is read with the system `df` command for the configured `diskMount` path.
- Ping latency requires the system `ping` command to be installed and executable by the MagicMirror process.

## Development

Run the lightweight syntax check before submitting changes:

```sh
npm test
```

## Temperature Colors

The CPU temperature is color-coded using the same scale as [MMM-RemoteTempMonitor](https://github.com/mrjrask/MMM-RemoteTempMonitor). Each value is the temperature (°C) at which that color starts; below `warm` is green.

```javascript
tempThresholds: {
    warm: 50,        // 50-55°C: lime (below 50°C: green)
    warmer: 55,      // 55-60°C: yellow
    hot: 60,         // 60-65°C: amber
    hotter: 65,      // 65-70°C: orange
    veryHot: 70,     // 70-75°C: red-orange
    severe: 75,      // 75-80°C: red
    critical: 80,    // 80-85°C: purple (pulsing)
    extreme: 85      // 85°C+: magenta (fast pulse)
}
```

You can override any subset of these in your config.
