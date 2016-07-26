The <b>index.html</b> containing a visualization of all the results from the test (errors, mean response times, requests per second, etc) can be found at ```GATLING_HOME/results/<name_of_scenario_description/index.html```
See description/interpretation of each section below

## Active Users along the Simulation

Gives a timeline showing the number of active users running the simulation over the duration of the test

![Active Users](https://github.com/Tzinov15/GatlingConsul/blob/master/images/active_users_along_simulation.png).

## Response Time Distribution

Gives the distribution of response times for every single request that was made. Includes successful and unsuccessful requests
![Response Time Distribution](https://github.com/Tzinov15/GatlingConsul/blob/master/images/response_time_distribution.png).

## Response Time Percentiles over Time

Gives the response time percentiles for successful requests over time. This graph seems to most helpful when turning on only the min and max percentiles (otherwise too much data is present). Each data point provides the response time percentiles for all responses that came back in that second. So if only one response came back at a particular second, all the percentile values would be identical for that data point
![Response Time Percentiles](https://github.com/Tzinov15/GatlingConsul/blob/master/images/response_time_percentiles.png).
![Response Time Percentiles](https://github.com/Tzinov15/GatlingConsul/blob/master/images/response_time_percentiles_second.png).

## Requests Per Second
Gives the number of requests per second being made as part of the simulation at any point in time. This number will be a function of the scenario itself(how many http requests a single simulation will be making) as well as a function of the number of users simultaneously running that scenario. This provides the overall number of requests being made on the system 
![Request Per Second](https://github.com/Tzinov15/GatlingConsul/blob/master/images/requests_per_second.png).