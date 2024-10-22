**Topics Week 5 NoBikeStrike**
* Implemented changes to the bike and spawning system (BUG FIXING)
* Data Logging

-Implemented changes to the bike and spawning system. This fixed many problems and solved the problem that the bike was just put in there and not spawned in. It now is still put in there differently, as it is put in there instead of the manual car, so this is not an option anymore, but the bike now is. This should also solve the visibility problems and has solved the camera problem, as the camera is now added to the bike directly instead of being linked to it. The setup of the "woonerf" was unfortunately lost because of merging difficulties and some bugs, so this is going to be rebuilt and will most likely be ready by next week. This would mean that we would have most of the problem setup by next week and would be ready to test the scenario and see if we could fine tine the scenario and would be able to look how we would record the required data. The tutorial has been really useful in getting to this point, as until now, we have been stuck at basically the same thing for almost a week, which was solved with Pavlo Bazilinskyy within 10 minutes, so more tuturials would help.
![Schermafbeelding 2024-10-11 152403](https://github.com/user-attachments/assets/9763d374-8df6-48a9-bba7-b4bea8035ed2)
<br>

-Data Logging
The Matlab code has been expanded to work with boolean values. Now, more research needs to be done to log new extra data when playing the game, but it is still discussed whether this is needed, because we may be able to draw sufficient conclusions based on the current data that is being logged. Also, we thought it would be a good idea to be able to plot the player's path during the simulation. Therefore, the Matlab code is now able to plot the player paths, as shown below. 
<br>

![pedestrianpath](https://github.com/user-attachments/assets/4a921434-5133-4eaf-958d-8bed81b96f4b)

- However, now that the bicycle is correctly implemented into the game, the data conversion to csv is no longer working for this role. Since this is very important, this problem has to be solved first.
<br>

- After the bike was set up correctly, the AV spawn and waypoints could have been added. An issue of sudden acceleration or deceleration of the AV still occurs, though will be fixed shortly. Vehicle dynamics need to work precisely due to the narraw environment of our Woonerf-Bike scenario.
<br>

- Issue: Unfortunately we spent most of the week trying to fix the technical setup.