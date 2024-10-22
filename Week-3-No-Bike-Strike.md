**Topics Week 3 NoBikeStrike**
* Detailed Scenario Ideas
* Adding Bike Physics
* Adding Bike Lanes
* Data Logging & Waypoints for the AV

***
* - Decide where the simulation takes place. We would like to build a scenario that focuses on interactions between cyclists and AVs. The higher speed of the cyclist in comparison with the pedestrian create a more critical scenario. Below is a picture with different locations for the parking lot and cycling path, and there are 2 drawings indicating arguments for and against a scenario

<img width="905" alt="image" src="https://github.com/user-attachments/assets/df4599b2-e48b-44ad-9d92-3a551e22a5de">

![IMG_1984](https://github.com/user-attachments/assets/7a77fc83-8cfe-43ad-960c-4763d728cfeb)
>  Arguments: Faster Speeds, predictability of cyclist lower, bigger impact, less alternatives: -> AV slows down, or continues; How would AV passengers feel?; Cyclists who ignore traffic rules, rules of right of way
<br>

![IMG_1985](https://github.com/user-attachments/assets/ac0e9130-3950-40f1-a2bb-ec823a989e8f)
> Arguments: Lower speed scenario, how are things done currently? -> Rear lights, guidance lines on the floor; -> how would cyclists react? 
<br>


***

*Waypoints: We've discovered how to add and change waypoints for the car to drive in the experiment. It is under experimentdefinitions > base and then double traffic circuit. on the left you should now have different waypoints which the autonomous car should take. The AV will follow the speed and acceleration of the waypoints, as long as the triggers are active.

***

<br><br>
*Changing the game world: The urban environment for the experience now features bike lanes on all urban roads and intersections. New textures and materials were added, and the roads have been updated with the new material. The new assets are based on existing assets. Walking around the world already feels much more "friendly" with red bike lanes on the road.

<img width="530" alt="Screenshot 2024-09-29 at 18 16 50" src="https://github.com/user-attachments/assets/fc4534ab-bc17-4c7f-adf9-ef4845c420f4">


***

<br>
*Bike Working: Figuring out rigidbody and capsule colliders to add to the bike to make it interact with the environment. Adding scripts to give controls to move the bike.


<br>
* Bike Movement: Bike can now move in the world and has rotating wheel and steering that turns. Bike can furthermore fall down if it is hit hard enough. Still do not know how the bike can be added to the menu. Now works by taking over the camera of the car and I am quite sure that the bike will always move even if the camera is situated in the car. We should find out how we could add it to the menu and make it one option without it moving when not active. The videos below show how the bike works.


https://github.com/user-attachments/assets/732cc925-c7e5-4c81-b3ff-9752adeb528d

https://github.com/user-attachments/assets/68215c94-422c-40e3-93f1-4e3cc4b0e8fc

***
* Data logging: We also looked at how we can access the data that is logged during the game. We were able to import te data in Excel and make plots based on this data. The next step is to figure out how to log data of the cyclist and what data we want to analyse (e.g. speed, position, eye contact, etc.)