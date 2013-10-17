* Download the [newest release](https://github.com/agents4its/mobilitytestbed/releases/) of the testbed and extract it on your hard drive. The download may take a while, since the archives are around 200MB in size. The archive should contain a folder named "mobilitytestbed-*".
* Import the extracted testbed into your [Eclipse](http://www.eclipse.org/downloads/) workspace: 

**File** > **Import** > **General** > **Existing Projects into Workspace** > browse to locate the newly extracted "mobilitytestbed-\*" folder as a **root directory** > make sure that all three projects ( **mobilitytestbed**, **mobilitytestbedvisio** and **kmlexporter**) are found and checked > click **Finish**

* Create a new folder called **experiments** in your "mobilitytestbed-*/mobilitytestbedvisio/" directory.
* Download the basic "The Hague, 20 vehicles" benchmark from our [Benchmarks](https://github.com/agents4its/mobilitytestbed/wiki/Benchmarks) page. Extract the **hague_20_drivers** folder within to your newly created **experiments** folder. Feel free to download and use other benchmarks as well - each of them contains different on-demand traffic scenario.

* Now you should be ready to use the testbed. To try if everything is installed correctly, use the Project Explorer of Eclipse to locate the **Main.java** file among the sources of **mobilitytestbedvisio** project (not the "mobilitytestbed" one!), open it (double click) and run it (Ctrl+F11).

***

Learn how to conduct experiments in the [User's Guide part 2](http://github.com/agents4its/mobilitytestbed/wiki/User%27s-Guide:-2.-Conducting-an-Experiment).


[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/5456c0d15d48f5f2e414a43d0fabd236 "githalytics.com")](http://githalytics.com/agents4its/mobilitytestbed)
[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/7a60325d9c1f80a0d1ce46e584ac6482 "githalytics.com")](http://githalytics.com/agents4its/mobilitytestbed)
