# Setting Up Gatling

## Windows:

### Copy Bundle
Copy the ```gatling-charts-highcharts-bundle-2.2.2``` folder into your directory of choice. <b>!! IMPORTANT !! </b> Due to the MAX_PATH limitation in the Windows API, it is recommended to copy the gatling bundle directory under your C drive to prevent issues from Gatlings deeply nested libraries which could result in a file path longer than 260 characters </br>

### Set Environment Variables
Go to the ```Search``` window in Windows and search for <i> Environment Variables </i> and click on ```Edit the system environment variables```. Set <b> GATLING_HOME </b> equal to the location of the Gatling bundle. (If you put it under your C drive it should be set to ```C:\gatling-charts-highcharts-bundle-2.2.2```. Set <b>Path</b> equal to ```GATLING_HOME/bin``` (If you put it under your C drive it should be set to C:\gatling-charts-highcharts-bundle-2.2.2/bin)


## Mac/Linux:

### Copy Bundle
Copy the ```gatling-charts-highcharts-bundle-2.2.2``` folder into your directory of choice

### Set Environment Variables
Gatling is able to read these in at runtime therefore you do not need to set them ahead of time


# Running Gatling
Navigate to ```GATLING_HOME/bin``` and run the respective gatling file (```gatling.bat``` on Windows and ```gatling.sh``` on Mac/Linux)

You will be prompted to choose a simulation number. Choose the scenario you wish to run <br>
Choose a simulation id (this is the id which will be prepended to the results folder containing the index.html which has the visualized results) and press enter<br>
Provide a description and press enter. Your test will now start!
