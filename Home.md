Welcome to the K2-D2 in progress Documentation 

The K2-D2 is a set of pilot Tools that can more or less replace all Kerbalnaut actions on the vessel.
It mainly plays with Throttles, SAS and time warp to compute the (almost) optimum way to rotate and burn.

The current Version (0.8.1) can 

![2023-04-30 12_43_39-Kerbal Space Program 2](https://user-images.githubusercontent.com/11272483/235348895-3e3a2641-8239-4bd7-a3ef-0ba411b69f93.png)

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

Here is graph of the different phases:
![image](https://user-images.githubusercontent.com/11272483/235349907-63ea68b9-bba7-497d-955a-70c08f946df1.png)






