# The Maneuver Node Player. 

Progress : **4/5**

Executes the next node. It can be configured using Main game, [Flight Plan](https://spacedock.info/mod/3359/Flight%20Plan) or Maneuver Node Controller
[Maneuver Node Controller](https://spacedock.info/mod/3270/Maneuver%20Node%20Controller)

![Node@0 7x](https://github.com/cfloutier/k2d2/assets/11272483/349c5f7f-29cd-4876-bee7-2e04df54b35c)

* **The Node info** gives quick infos on the next node.

can be hidden using settings : 
![image](https://github.com/cfloutier/k2d2/assets/11272483/000da2b6-96ec-482d-b357-0ab667ff8791)

* **Start/Stop** : Start or Stop the pilot
* **Pause** : Pause the game when the node is executed
* **Pilot Infos** : gives information on the current pilot Phase

## Phases

The Pilot is divided in a succession of phases.

![image](https://user-images.githubusercontent.com/11272483/235349907-63ea68b9-bba7-497d-955a-70c08f946df1.png)

Iddle : wait for a Node to be detected
Ready : a Node is found, just wait for start

### Turn
 The SAS is used to point in the direction of the Node.

#### Settings
![image](https://github.com/cfloutier/k2d2/assets/11272483/1c4d3a12-07c0-4c81-9e71-91cac2080e75)

* **Max Angle** : accepted angle difference before starting burn Phase. You can adjust this if your ship can't not reach the awaited precision
* **Max Angular speed** : accepted angular speed before starting burn Phase. Use higher values to if you can't stop your vessel from moving (it won't be really precise :) )
 
### Warp 
Uses Time warp to be the closer to Node start execution time.

#### Settings

![image](https://github.com/cfloutier/k2d2/assets/11272483/4180fe8d-cbe5-40a8-837e-ab266ba46c47)

(Settings also used in **Landing Pilot**)

* **Auto Warp** : Warp can be skipped. the Burn phase start then with a wait for burn time phase, where manuam time warp is accepted
* **Warp Speed** : how speed depends on remaining time. The 2 value (default) is quite a good compromise to avoid missing the start
* **Before** : a small amount of second before the next phase. very usefull for time warp to come back to x1 and for attitude to point to the good direction. Add some seconds for heavy vessels to let it have the time to turn
 
### Burn
Burn the main Thust to reach the wanted dV

#### Settings

![image](https://github.com/cfloutier/k2d2/assets/11272483/115d1917-a4e1-4d54-9c74-d25e7bb25d9f)

* **Adjusting rate** : is a ratio how to slow down throttle during this **Slow-Burn** phase
* **Precision** : is the accepted remaining dv threshold.

### Experimental settings

Those settings are mainly use using debug.

![image](https://github.com/cfloutier/k2d2/assets/11272483/f2a1d1ef-3b7c-4164-8056-6025b9165e07)

* **Start Burn At** : let you choose when to burn.
  * **at T0** : at the exact time the node start (the défault and mainly the best option for hand created nods)
  * **before** : before some configurables seconds.
  * **mid-duration** : half of the duration of the burn phase. Can bo better for Lift-off circularize. 

* **Rotate During Burn** : continue to follow the Node direction during burn. From my opinion this lead to more trouble than precision.

## Flight Plan link

The pilot is coupled with the [Flight Plan](https://spacedock.info/mod/3359/Flight%20Plan) Mod

If no Node is detected and if Flight Plan is installed you could add node to circularize the orbit.

This option is still in debugging phase... sometime it creates very invalids nodes and I can't figure why for the moment. use it with caution and check the node in the Map View. 

If the node is still invalid, (unpaused) wait for a few second, pause again and add a new node again. 

## What is missing - TODO and known Bugs

* Running several nodes
* Bug With Flight plan creation. 
