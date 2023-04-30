Welcome to the K2-D2 in progress Documentation 

The K2-D2 is a set of pilot Tools that can more or less replace all Kerbalnaut actions on the vessel.
It mainly plays with Throttles, SAS and time warp to compute the (almost) optimum way to rotate and burn.

The current Version (0.8.1) can 

![2023-04-30 12_43_39-Kerbal Space Program 2](https://user-images.githubusercontent.com/11272483/235348895-3e3a2641-8239-4bd7-a3ef-0ba411b69f93.png)

[Node](Node.md)

* [Node](#Node) : Execute Maneuver Nodes 
* [Circularize](#Circularize) Create simple Circularize Maneuver Nodes
* [Landing](#Landing) : Detect if there is a collision and try to land the closer to this point
* [Drone](#Drone) : fly by choosing your vertical speed, very costly in fuel. but it creates a full new game play.
* [List](#Lift) : A simple Lift-Off and ascent profile. 

# Settings. 

The Settings are opened using the gear Icon ![image](https://user-images.githubusercontent.com/11272483/235349169-377c64ea-1ba6-4eff-9ee2-92386fcace2b.png)

It is different for each Pilot and divided with fold out chapter.

![image](https://user-images.githubusercontent.com/11272483/235349216-1a1a42c3-5549-4a85-9bc2-b133e070c686.png)

This choice seems a good idea at the beggining but can be a little bit confusing some time. I'll change this one day
The full description of each settings is on each Pilot documentation

The `Dbg Mode` shows in progress feature and debug information on each pilot. it's a `Very Verbose Mode`

# Node 

The Maneuver Node Execution. 

## Phases
Here is graph of the different phases:

![image](https://user-images.githubusercontent.com/11272483/235349907-63ea68b9-bba7-497d-955a-70c08f946df1.png)

## Settings
Each phase has it's own settings

![image](https://user-images.githubusercontent.com/11272483/235349945-64f12a22-a5e3-4a9a-8ba9-ed6934d8e21b.png)

* **Show Node Infos** : add a description of the next Node in the main UI
* **Start Burn At** : let you choose when to burn.
  * **at T0** : at the exact time the node start (the défault and mainly the best option for hand created nods)
  * **before** : before some configurables seconds.
  * **mid-duration** : half of the duration of the burn phase. Can bo better for Lift-off circularize. 

This option could be removed in future 

![image](https://user-images.githubusercontent.com/11272483/235350147-fb182a9a-6501-4232-80a7-97edd26410fc.png)

* **Max Angle** : accepted angle difference before starting burn Phase
* **Max Angular speed** : accepted angular speed before starting burn Phase

![image](https://user-images.githubusercontent.com/11272483/235350210-fadd1504-8f3b-43c7-b84e-778f4f21e6df.png)

Common settings also used in **Landing Pilot**

* **Auto Warp** : Warp can be skipped. the Burn phase start then with a wait for burn time phase, where manuam time warp is accepted
* **Warp Speed** : how speed depends on remaining time. The 2 value (default) is quite a good compromise to avoid missing the start
* **Before** : a small amount of second before the next phase. very usefull for time warp to come back to x1 and for attitude to point to the good direction. Add some seconds for heavy vessels to let it have the time to turn

![image](https://user-images.githubusercontent.com/11272483/235350414-8952b69e-7326-4695-909b-4766c4cb05cc.png)

The Burn phase burn until one second of burn left then it starts the **Slow-Burn** adjusting phase.

* **Adjusting rate** : is a ratio how to slow down throttle during this **Slow-Burn** phase
* **Precision** : is the accepted remaining dv threshold.







