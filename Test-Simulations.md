
The prebuilt simulations are located under ```gatling-charts-highcharts-bundle-2.2.2/user-files/simulations/Consul/``` <br>
<li> SlamHeartBeating: This test will register 50 Consul services over 10 seconds, and then have each one of those services "heartbeat" (GET <b>/v1/agent/check/pass/:checkID</b>), simulating load on Consuls health checking routes
<li> SlamKeyValue: This test will generate 1000 test users, and then have each one of those test users create a new Consul Key Value Pair (PUT <b>/v1/kv/<key></b>), simulating load on Consuls Key Value storage
<li> SlamRegister: This test will register 500 random Consul services over 3 seconds <br>(PUT <b>/v1/agent/service/register</b>), simulating load on Consuls service registration routes

