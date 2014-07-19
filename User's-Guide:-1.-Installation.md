* Download the [newest release](https://github.com/agents4its/mobilitytestbed/releases/) of the testbed and extract it on your hard drive. The download may take a while, since the archives are something under 100MB in size. The archive should contain a folder named "mobilitytestbed-*". (Note: We recommend storing the source codes of the testbed outside of your Eclipse workspace.)
* Import the extracted testbed into your [Eclipse](http://www.eclipse.org/downloads/) workspace: 

**File** > **Import** > **General** > **Existing Projects into Workspace** > browse to locate the newly extracted "mobilitytestbed-\*" folder as a **root directory** > make sure that all six projects ( **CentralizedExample**, **DecentralizedExample**, **mobilitytestbed**, **mobilitytestanalyzer**, **mobilitytestbeddbtokmlexporter** and **mobilitytestbedgenerators**) are found and checked > click **Finish**

* Create a new folder called **experiments** in your "/mobilitytestbed-*/" directory.
* Download the basic "The Hague, 20 vehicles" benchmark from our [Benchmarks](https://github.com/agents4its/mobilitytestbed/wiki/Benchmarks) page. Extract the **hague_20_drivers** folder within to your newly created **experiments** folder. Feel free to download and use other benchmarks as well - each of them contains different on-demand traffic scenario.

* Now you should be ready to use the testbed. To try if everything is installed correctly, use the Project Explorer of Eclipse to locate the **Main.java** file among the sources of **CentralizedExample** project (it's in the "cz.agents.agentpolis.darptestbedvisio" package), open it (double click) and run it as Java application (Ctrl+F11).

***

Learn how to conduct experiments in the [User's Guide part 2](http://github.com/agents4its/mobilitytestbed/wiki/User%27s-Guide:-2.-Conducting-an-Experiment).

[![Analytics](https://ga-beacon.appspot.com/UA-1173979-12/mobilitytestbed/wiki/usersGuide1?pixel)](https://github.com/igrigorik/ga-beacon)
