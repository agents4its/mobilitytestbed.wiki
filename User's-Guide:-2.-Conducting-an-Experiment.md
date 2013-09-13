After performing the steps from [User's Guide part 1](https://github.com/agents4its/mobilitytestbed/wiki/User%27s-Guide:-1.-Installation), you should have two projects ( **mobilitytestbed** and **mobilitytestbedvisio** ) imported into Eclipse and at least one benchmark scenario extracted in the **experiments** folder.

### Running the simulation from Eclipse
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide1.png|frame|float|align=right|width=150px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide1.png)
* To run the simulation with default settings, just browse the **mobilitytestbedvisio** project in Eclipse project explorer (left side of the screen), locate the **Main.java** file, open it and **press Ctrl+F11**.

By default, the testbed will run a simulation of a small benchmark scenario ( **dublin_5_drivers** ), using the example **centralized** algorithm, which is implemented by the following class in the **mobilitytestbed** project: /mobilitytestbed/src/main/java/cz/agents/agentpolis/darptestbed/simmodel/agent/dispatching/logic/DispatchingLogicExample.java

You will learn how to implement your own algorithms in following parts of this User's Guide.

### Necessary Settings
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide2.png|frame|float|align=right|width=250px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide2.png)

* To **switch the algorithm** to a **decentralized** one, you simply need to locate a 
`static boolean CENTRALIZED = true;` line within the Main.java file and change the value to `false`.
* To **change the benchmark** scenario, locate the `static String BENCHMARK_DIR = "experiments/dublin_5_drivers";` line and set the path to some other directory containing the benchmark that you want to use.

### Viewing the Visualizations
[ [[https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide3.png|frame|float|align=right|width=150px]] ](https://raw.github.com/agents4its/mobilitytestbed/screenshots/usersGuide3.png)
* Once the simulation is finished, the testbed should generate a collection of KML and KMZ files in the **mobilitytestbed/experiments/your_benchmark_name/results/0/visualizations** folder (where "your_benchmark_name" is substituted by the name of whatever benchmark you are using).

### Running the simulation from commandline

### Alternative configurations

