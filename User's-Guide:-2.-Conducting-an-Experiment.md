After performing the steps from [User's Guide part 1](https://github.com/agents4its/mobilitytestbed/wiki/User%27s-Guide:-1.-Installation), you should have two projects ( **mobilitytestbed** and **mobilitytestbedvisio** ) imported into Eclipse and at least one benchmark scenario extracted in the **experiments** folder.

***
### Running the simulation from Eclipse
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide1.png|frame|float|align=right|width=120px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide1.png)
* To run the simulation with default settings, just browse the **mobilitytestbedvisio** project in Eclipse project explorer (left side of the screen), locate the **Main.java** file, open it and **press Ctrl+F11**.

By default, the testbed will run a simulation of a small benchmark scenario ( **dublin_5_drivers** ), using the example **centralized** algorithm, which is implemented by the following class in the **mobilitytestbed** project: /mobilitytestbed/src/main/java/cz/agents/agentpolis/darptestbed/simmodel/agent/dispatching/logic/DispatchingLogicExample.java

You will learn how to implement your own algorithms in following parts of this User's Guide.

***
### Necessary Settings
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide2.png|frame|float|align=right|width=250px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide2.png)

* To **switch the algorithm** to a **decentralized** one, you simply need to locate a 
`static boolean CENTRALIZED = true;` line within the Main.java file and change the value to `false`.
* To **change the benchmark** scenario, locate the `static String BENCHMARK_DIR = "experiments/dublin_5_drivers";` line and set the path to some other directory containing the benchmark that you want to use.

***
### Viewing the Visualizations
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide3.png|frame|float|align=right|width=130px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide3.png)
* Once the simulation is finished, the testbed should generate a collection of KML and KMZ files in the **mobilitytestbed/experiments/your_benchmark_name/results/0/visualizations** folder (where "your_benchmark_name" is substituted by the name of whatever benchmark you are using).

* Now you should open **Google Earth** and drag-and-drop all those generated files to it.
* Once the KML and KMZ files are loaded into Google Earth, you need to take a look at the top left corner of the window. There are **two time sliders** (take a look at the images below). You need to **drag the left slider** just next to the right one, so that they connect. Now you can either **click the Play** button above them to animate the simulation run or adjust the right slider to control the visualization time manually.
* You can also enable or disable loaded layers using the checkboxes in the "Places" section on the left side of Google Earth window.

[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide4.png|frame|float|align=left|height=200px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide4.png)
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide5.png|frame|float|align=left|height=200px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide5.png)
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide6.png|frame|float|align=left|height=200px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide6.png)


***
### Simulation Results
* After the simulation, the testbed also computes various aggregated metrics and saves them in the **result_simulation_report.txt** file in the **mobilitytestbed/experiments/your_benchmark_name/results/0/** folder. It contains the information such as average passenger travel/wait time, total distance driven, algorithm's computation times, CO2 emissions, etc.

***
### Running the simulation from commandline

***
### Alternative configurations

