Courtesy of [`icua`](https://github.com/dicelab-rhul/icua2), `matbii` supports eye-tracking out of the box. Currently only [tobii pro eye trackers](https://www.tobii.com/) are supported. If you want to make use of another eyetracker brand, see this section.

# Configuration

Eye tracking can be configured via the [main configuration file](https://github.com/dicelab-rhul/matbii/wiki/Configuration).

- `uri (str | None)`: The eye tracker address (example: `'tet-tcp://172.28.195.1'`). If left unspecified `matbii` will attempt to find an eye tracker. Defaults to: `None` (unspecified).
- `sdk (str)`: The eye tracking SDK to use, current options are: `['tobii']`. Defaults to: `'tobii'`.
- `enabled (bool)`: Whether eye tracking is enabled. Defaults to: `False`.
- `moving_average_n (int)`: The window size to used to smooth eyetracking coordinates. Defaults to: `5`.
- `velocity_threshold (float)`: The threshold on gaze velocity which will determine saccades/fixations. This is defined in screen space, where the screen coordinates are normalised in the range [0,1]. **IMPORTANT NOTE:** different monitor sizes may require different values, unfortunately this is difficult to standardise without access to data on the gaze angle (which would be monitor size independent). Defaults to: `0.5`.

## Finding your eye tracker URI

### Tobii

TODO take some screen shots!

## Eye tracker API

Like all devices eye trackers are encapsulated in `IOSensor`s. These allow an agent to observe events that come from an IO stream. 

TODO







