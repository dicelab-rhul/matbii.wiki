# Tasks

Matbii is a multi-task application, tasks are composed of the following files:

- `mytask.svg(.jinja)`
- `mytask.schema.json` AND/OR `mytask.json`
- `mytask.sch`
- `mytask_user.py`
- `mytask_agent.py`

## The task state

The state files: 
- mytask.svg(.jinja)
- mytask.schema.json AND/OR mytask.json
are used to specify the task UI. 

The simplest (non-templated) version of this uses an SVG file `mytask.svg`.

For more complex tasks that require some configuration on start-up we make use of `mytask.svg.jinja` along with the (optional) configuration files:
- `mytask.json`
- `mytask.schema.json`

The Jinja2 (TODO LINK) templating engine is used produce the final SVG based on some `context` (configuration) data. This data can be provided programmatically (as a python dictionary) or from the two configuration files.

`mytask.json` is a loaded and used context for `mytask.svg.jinja`
`mytask.schema.json` is used to validate the `mytask.json` and any runtime context provided, it must also provide default values for all configuration options present in `mytask.svg.jinja`. Validation is done via the `cerberus` (TODO link) package, which has its own easy to use format (specified as JSON). 

The `mytask.schema.json` is especially useful if your task is intended to be configured by users other than yourself - e.g. an RA running an experiment, as it will provide meaningful error messages where there are issues with the configuration.

## The task schedule

The task schedule determines __when__ the state changes, this is specified in the `mytask.sch` file. This file is parsed using the `pyfuncschedule` package (TODO LINK). 

Schedule files contain a list of actions of the form*:

`ACTION(...) @ [T1, T2, ...] : R`

Where T1, T2, ... are times to wait before executing the action ACTION (see next section for a discussion of actions). R is the number of times to repeat the given sequence of wait times, the special character `*` means repeat forever. 

Example:
`move("left") @ [1]:10` will execute the action `move` with parameter `"left"` 10 times, (approximately) once every second.

For more examples see the `pyfuncschedule` documentation (TODO link). 

### Task evolution 

The task schedule references actions, each action modifies the state in some way and must be implemented in python as part of an `Actuator`.
An event-based API is provided to modify the underlying XML.
TODO DOCUMENT THIS.

### Specifying user actions

Similarly to the actions which modify the state via a schedule, we must also specify how the user can change the interface. We must again create an `Actuator` and a collection of actions that the user can take. 

This `Actuator` maps user input events (e.g. `MouseButtonEvent`) to actions that modify the state. 
TODO DOCUMENT THIS.

