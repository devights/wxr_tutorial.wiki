This is an application for getting weather data, building a python server that processes it, has a REST API, and a web client for viewing weather data.

![system diagram](https://raw.githubusercontent.com/wiki/devights/wxr_tutorial/images/system_diagram.jpg)

# Getting Started
Once you've completed the steps in the readme you should first create your own branch to work on with `git checkout -b mybranch`.  This will give you your own place to work on the code without messing up the master branch


After that you'll notice that 3 tests are failing.  In [weather.py](https://github.com/devights/wxr_tutorial/blob/master/weather.py#L45) you 
will see get_current_temperature, get_current_windspeed, and  get_hourly_temperature are not implemented.  Your task is to impement these methods in a way that lets the tests pass.  Looking at get_alerts should give you an idea of how to complete the tasks.  You can look at the data coming from the API in [onecall.json](https://github.com/devights/wxr_tutorial/blob/master/onecall.json)

Once that's done you can commit and push your **tested and working** solution with `git commit -am 'completing tasks'` and pushed with `git push --set-upstream origin mybranch`

Documentation for the weather API can be found [here](https://openweathermap.org/api/one-call-api)