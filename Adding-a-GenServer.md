The next set of requirements focuses on the application starting a `GenServer`. I have made the following assumptions:

* The `GenServer` will be called `:user_server`
* The `Remote.Supervisor` will supervise the `:user_server` using the default strategy detailed in `application.ex`
* The `:name` of the `:user_server` will default to `__MODULE__` but can be passed in to simplify testing
* The interval will be defined in configuration and default to 60 seconds
* The `min` and `max` values will be defined in configuration and default to `0` and `100` respectively 
* The limit for records returned will be defined in configuration and default to `2` 

[See feedback](https://github.com/abarr/remote/wiki/10.-Feedback)


## Requirements

