Written on 0920

**Topics Week 2 NoBikeStrike**
* Gain more experience in Unity
* Add Bicycle to Unity
* Try host and client session
<br>


- #Gain more experience in Unity:

This week, we started familiarising ourselves with Unity. We explored the files in the project and how to start a game. We drove around the map as a driver and a passenger of an AV. We also tried out the multiplayer option, but we have some issues. Currently, only two people can connect with each other, and only one host is working. This is something to explore further next week.
Also, the location for our scenario will be determined next week. We will see whether there is a fitting spot on the current map, or if we need to add things to the area to make the scenario more representable.

* -> Explore what scripts are needed for objects to move
* -> Explore requirements for multi-player scenario
* -> Explore area to determine location for future scenario
* -> "Space Bar" key is a better brake


- Add Bicycle to the Project: 

While discovering Unity's features, we tried adding a bicycle to the project. We found a free bicycle model in the Unity Asset Store (https://assetstore.unity.com/packages/3d/vehicles/land/low-poly-bicycle-5-262688). We uploaded this model into the project and placed it inside the map. Currently it is a non-moveable object, so it has no physics to it. We attempted to add physics to the bicycle and make it a playable role in the game, but so far it is not working. That will be another goal to complete in the next weeks. To do this, we should have a clear view of what scripts are used to move vehicles and make them playable.

_Issue: Add script to make it moveable instead of static_
* -> Add object to Unity (bright green make)
* -> Make it appear on the map
* -> How to make it move: (Idea: Chance visuals of the pedestrian class)
* -> Which scripts need to be altered, and what could be copied from other classes


- Set Up Multi-Player Session
As mentioned above, we tried out the multiplayer feature in the game. So far, it is only working with two laptops. The issue is quite odd because it does not work anymore when the host and client swap positions. We tried different solutions such as trying all the IP addresses that we could find on our laptops and making sure that our Unity projects were identical, but the client did not connect to the host.

* -> Make sure everybody is in the same version
* -> Use correct IP Address to join


Next Steps:
* -> Create a scenario, what exactly happens, and what location: 
* -> Make bicycle move