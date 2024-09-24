Tasks:

* - Determine where on map the scenario should happen and what exactly should happen.
* - Try to solve multiplayer issues (-> ASK Q&A; @Ian)
* - Make the bike move (look at which scripts do what)
* - Add bike lane (@Alex is trying to get it done)
* - How to make the AV move with way points, how does the data logging work?

<br>
<br>


* - Scenario Ideas*

![IMG_1984](https://github.com/user-attachments/assets/7a77fc83-8cfe-43ad-960c-4763d728cfeb)
> Arguments: Faster Speeds, predictability of cyclist lower, bigger impact, less alternatives: -> AV slows down, or continues; How would AV passengers feel?; Cyclists who ignore traffic rules, rules of right of way
<br>

![IMG_1985](https://github.com/user-attachments/assets/ac0e9130-3950-40f1-a2bb-ec823a989e8f)
> Arguments: Lower speed scenario, how are things done currently? -> Rear lights, guidance lines on the floor; -> how would cyclists react? 
<br>
* - Decide where the simulation takes place. Below is a picture with different locations for the parking lot and cycling path.

<img width="905" alt="image" src="https://github.com/user-attachments/assets/df4599b2-e48b-44ad-9d92-3a551e22a5de">

* - Found how to put in waypoints for the car to drive in the experiment. It is under experimentdefinitions > AICarTracks and then double click traffic circuit. on the left you should now have different waypoints which the autonomous car should take.

<br>
Figuring out rigidbody and capsule colliders to add to the bike to make it interact with the environment. Adding scripts to give controls to move the bike.

<br>

KEY "E" & "Q" turn on vehicle indicators<br>
Adding 2D Objects to the Playable world (Bike lanes) works now. (2D Object > Sprite) -> Alex