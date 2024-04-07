# The Maneuver Node Player. 

Executes the next node. It can be configured using Main game, [Flight Plan](https://spacedock.info/mod/3359/Flight%20Plan) or Maneuver Node Controller
[Maneuver Node Controller](https://spacedock.info/mod/3270/Maneuver%20Node%20Controller)


![Node@0 7x](https://github.com/cfloutier/k2d2/assets/11272483/349c5f7f-29cd-4876-bee7-2e04df54b35c)

* **The Node info** gives quick infos on the next node.
* **Start/Stop** : Start or Stop the pilot
* **Pause** : Pause the game when the node is executed
* **Pilot Infos** : gives information on the current pilot Phase

## Phases

The Pilot is divided in a succession of phases.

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







