# Data Availability README

This folder contains exported simulation data from `a11.m`, `b32.m`, and `c32.m` for data availability analysis and reproducible experiments.

## File Naming Rule

- `a11_data_availability.mat`: data exported from `a11.m`; MATLAB variable name: `a11`.
- `b32_data_availability.mat`: data exported from `b32.m`; MATLAB variable name: `b32`.
- `c32_data_availability.mat`: data exported from `c32.m`; MATLAB variable name: `c32`.
- `all_data_availability.mat`: combined file containing `a11`, `b32`, and `c32`.

The naming pattern is:

```text
<case_id>_data_availability.mat
```

where `<case_id>` is `a11`, `b32`, or `c32`. For future versioned exports, append a date or version suffix, for example `c32_data_availability_20260613.mat`.

## How To Regenerate The Data

In MATLAB, switch to the project root directory and run:

```matlab
export_data_availability
```

The script regenerates all `.mat` files in this folder. For reproducibility, the export script fixes the random seed with `rng(1, 'twister')`.

## Common Fields

All three datasets contain the following fields:

| Field | Description |
| --- | --- |
| `case_id` | Case name: `a11`, `b32`, or `c32` |
| `source_script` | Original simulation script |
| `generated_by` | Export script used to generate the data |
| `generated_at` | Data generation timestamp |
| `random_seed` | Random seed used for the export |
| `dt_s` | Sampling time step, in s |
| `stop_time_s` | Simulation stop time, in s |
| `time_s` | Time vector, in s |
| `actual_heading_rad` | Actual heading angle, in rad |
| `actual_heading_deg` | Actual heading angle, in deg |
| `reference_heading_rad` | Reference heading angle, in rad |
| `reference_heading_deg` | Reference heading angle, in deg |
| `tracking_error_rad` | Heading tracking error, in rad |
| `tracking_error_deg` | Heading tracking error, in deg |
| `rudder_angle_rad` | Actual output rudder angle, in rad |
| `rudder_angle_deg` | Actual output rudder angle, in deg |
| `raw_control_rad` | Control-law output before saturation or event holding, in rad |
| `raw_control_deg` | Control-law output before saturation or event holding, in deg |
| `yaw_rate_rad_s` | Yaw rate, in rad/s |
| `yaw_rate_deg_s` | Yaw rate, in deg/s |
| `yaw_rate_derivative_rad_s2` | Yaw-rate derivative computed from the model right-hand side, in rad/s^2 |
| `yaw_rate_derivative_deg_s2` | Yaw-rate derivative computed from the model right-hand side, in deg/s^2 |

Sample counts:

- `a11`: 2401 samples, `dt_s = 0.5`
- `b32`: 12001 samples, `dt_s = 0.1`
- `c32`: 12001 samples, `dt_s = 0.1`

## Additional Fields In c32

`c32_data_availability.mat` also contains event-triggering and FNN norm data:

| Field | Description |
| --- | --- |
| `event_trigger_flag` | Boolean flag indicating whether an event is triggered at each sample |
| `event_trigger_index` | Sample indices where events are triggered |
| `event_trigger_time_s` | Event-triggering times, in s |
| `event_interval_s` | Time interval between consecutive triggered events, in s |
| `event_count_per_100s` | Number of triggered events in each 100 s window |
| `event_window_start_s` | Start time of each event-count window, in s |
| `event_window_end_s` | End time of each event-count window, in s |
| `event_cumulative_count` | Cumulative number of triggered events |
| `time_triggered_cumulative_count` | Cumulative count for the equivalent time-triggered case |
| `event_total_steps` | Total number of trigger-checking steps |
| `event_total_updates` | Total number of actual event-triggered updates |
| `event_reduction_rate_percent` | Update reduction rate relative to time-triggered control, in percent |
| `event_average_interval_s` | Average event-triggering interval, in s |
| `event_threshold_eta_z1_rad` | Heading-error triggering threshold, in rad |
| `event_threshold_eta_z2_rad_s` | Yaw-rate-error triggering threshold, in rad/s |
| `event_threshold_eta_u_rad` | Rudder-angle-change triggering threshold, in rad |
| `event_max_interval_s` | Maximum allowed interval without an event, in s |
| `fnn1_weight_l2_norm` | L2 norm of the FNN1 weight vector |
| `fnn2_weight_l2_norm` | L2 norm of the FNN2 weight vector |
| `fnn1_weight` | FNN1 weight matrix |
| `fnn2_weight` | FNN2 weight matrix |
| `fnn1_output` | FNN1 output |
| `fnn2_output` | FNN2 output |
| `steady_state_entry_flag` | Steady-state entry flag |
| `steady_state_exit_flag` | Steady-state exit flag |
| `steady_state_entry_count_per_100s` | Number of steady-state entries in each 100 s window |
| `steady_state_exit_count_per_100s` | Number of steady-state exits in each 100 s window |
| `steady_state_window_end_s` | End time of each steady-state statistics window, in s |

## MATLAB Loading Examples

Load one file:

```matlab
S = load(fullfile('data_availability', 'c32_data_availability.mat'));
c32 = S.c32;

plot(c32.time_s, c32.actual_heading_deg);
xlabel('Time (s)');
ylabel('Actual heading (deg)');
```

Load the combined file:

```matlab
D = load(fullfile('data_availability', 'all_data_availability.mat'));

t = D.a11.time_s;
psi = D.a11.actual_heading_deg;
delta = D.a11.rudder_angle_deg;
r = D.a11.yaw_rate_deg_s;
dr = D.a11.yaw_rate_derivative_deg_s2;
```

Load `c32` event-triggering and FNN norm data:

```matlab
D = load(fullfile('data_availability', 'c32_data_availability.mat'));
c32 = D.c32;

trigger_times = c32.event_trigger_time_s;
fnn1_norm = c32.fnn1_weight_l2_norm;
fnn2_norm = c32.fnn2_weight_l2_norm;
```

## Python Loading Example

```python
from scipy.io import loadmat

mat = loadmat(
    "data_availability/c32_data_availability.mat",
    squeeze_me=True,
    struct_as_record=False,
)
c32 = mat["c32"]

time_s = c32.time_s
actual_heading_deg = c32.actual_heading_deg
rudder_angle_deg = c32.rudder_angle_deg
yaw_rate_deg_s = c32.yaw_rate_deg_s
yaw_rate_derivative_deg_s2 = c32.yaw_rate_derivative_deg_s2

event_times = c32.event_trigger_time_s
fnn1_norm = c32.fnn1_weight_l2_norm
fnn2_norm = c32.fnn2_weight_l2_norm
```
