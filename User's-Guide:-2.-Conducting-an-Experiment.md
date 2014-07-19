After performing the steps from [User's Guide part 1](https://github.com/agents4its/mobilitytestbed/wiki/User%27s-Guide:-1.-Installation), you should have six projects ( **CentralizedExample**, **DecentralizedExample**, **mobilitytestbed**, **mobilitytestanalyzer**, **mobilitytestbeddbtokmlexporter** and **mobilitytestbedgenerators** ) imported into Eclipse and at least one benchmark scenario extracted in the **experiments** folder.

***
### Running the simulation from Eclipse
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide1.png|frame|float|align=right|width=120px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide1.png)
* To run the simulation with Centralized control mechanism and default settings, just browse the **CentralizedExample** project in Eclipse project explorer (left side of the screen), locate the **Main.java** file in the **cz.agents.agentpolis.darptestbedvisio** package, open it and **press Ctrl+F11**. 

By doing this, you will run a simulation on a small benchmark scenario ( **hague_20_drivers** ), using the example **centralized** conrol mechanism, which is implemented by the following class in the **CentralizedExample** project: **DispatchingLogicExample.java** (located in the cz.agents.agentpolis.darptestbed.simmodel.agent.dispatching.logic package)

You will learn how to implement your own control mechanisms in following parts of this User's Guide.

***
### Important Settings
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide2.png|frame|float|align=right|width=250px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide2.png)

* To **change the location of benchmark packages**, find the `private static String experimentsPath` variable and point it to any location on your filesystem.
* To **switch the benchmark** scenario, locate the `static String BENCHMARK_DIR = experimentsPath + "hague_20_drivers";` line and set the path to some other directory containing the benchmark that you want to use. 
* To **use** the **decentralized** control mechanism instead, you need to locate and 
run the Main.java class within the DecentralizedExample project.

***
### Viewing the Visualizations
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide3.png|frame|float|align=right|width=130px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide3.png)
* Once the simulation is finished, the testbed should generate a collection of KML and KMZ files in the **mobilitytestbed/experiments/your_benchmark_name/results/0/visualizations** folder (where "your_benchmark_name" is substituted by the name of whatever benchmark you are using).

* Now you should open **Google Earth** and drag-and-drop all those generated files to it.
* Once the KML and KMZ files are loaded into Google Earth, you need to take a look at the top left corner of the window. There are **two time sliders** (take a look at the images below). You need to **drag the left slider** just next to the right one, so that they connect. Now you can either **click the Play** button above them to animate the simulation run or adjust the right slider to control the visualization time manually.
* You can also enable or disable loaded layers using the checkboxes in the "Places" section on the left side of Google Earth window.

[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide4.png|frame|float|align=left|height=150px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide4.png)
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide5.png|frame|float|align=left|height=150px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide5.png)
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide6.png|frame|float|align=left|height=150px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide6.png)


***
### Simulation Results
* After the simulation, the testbed also computes various aggregated metrics and saves them in the **result_simulation_report.txt** file in the **mobilitytestbed/experiments/your_benchmark_name/results/0/** folder. It contains the information such as average passenger travel/wait time, total distance driven, algorithm's computation times, CO2 emissions, etc. The simulation report looks like this:
```
------ Simulation result -----------
Average passenger travel time (on-board) is :00:20:32
Max passenger travel time (on-board) is :07:55:51
Median passenger travel time (on-board) is :00:19:04
Average passenger ride time (on-board) is :00:15:03
Max passenger ride time (on-board) is :07:29:15
Median passenger ride time (on-board) is :00:13:37
Average passenger wait time is :00:05:28
Max passenger wait time is :03:20:47
Median passenger wait time is :00:04:46
Total vehicle distance driven (in kilometers):6440.6302740258425
Total values of CO2 [gram]:1004785.9950468318
Total values of CO [gram]:1275912.2064406131
Total values of NOx [gram]:246717.91363082107
Total values of PM10 [gram]:169853.74636538292
Total values of SOx [gram]:446848.52044731117
Total values of fuel [Liter] :450.0449994349306
Alg. real time :03:18:38
Simulation real time :03:24:15
```

***

### Scenario Settings
In addition to the simulation settings mentioned above, you can also configure individual benchmark scenarios by changing the values inside the **config/config.groovy** and **config/scenario.groovy** files under the benchmark folder. 

The **scenario.groovy** file contains, among others, these settings:
* **darpResultFileName**: specifies the name of the results file that should be generated (default: "simulation_report")
* **createVisualizations**: allows you to enable or disable the KML/KML visualization generation (default: true)
* **driverPopulationPath, passengerPopulationPath, vehicledatamodelPath**: contains the path to JSON files containing the passenger population wit requests, drivers and vehicles (defaults are specific for each benchmark)

The **config.groovy** file contains the following settings:
* **map**: Path to OSM file containing the road network (default is specific for each benchmark).
* **showVisio**: Enables or disables the runtime visualization of road network for debugging purposes (default: false).
* **showEventViewer**: Enables or disables the runtime visualization of events happening within the simulation (default: false).

***

Learn how to implement your own centralized (DARP) algorithm in [User's Guide part 3](https://github.com/agents4its/mobilitytestbed/wiki/User%27s-Guide:-3.-Implementing-your-own-Algorithm:-centralized) or decentralized coordination algorithm in [User's Guide part 4](https://github.com/agents4its/mobilitytestbed/wiki/User%27s-Guide:-4.-Implementing-your-own-Algorithm:-decentralized).

[![Analytics](https://ga-beacon.appspot.com/UA-1173979-12/mobilitytestbed/wiki/usersGuide2?pixel)](https://github.com/igrigorik/ga-beacon)



