**Topics Week 6 NoBikeStrike**
* Tech Support
* Improve Scenario
* Optimize Vehicle Path
* Tracking and Logging
* Further ToDos for the Weekend


***


* Tech Support: Make AV follow waypoints and speed instructions. Mostly bug fixes and removing hard-coded triggers. Also adjustment of accelerations, sets of speeds and testing. (Took much longer than we expected and had more problems then expected)

* Improve Scenario: Added objects to Woonerf Street to make it feel more realistic. Added a second curve to improve "woonerf" feeling, and reduce the long line of sight for cars to reduce perceived acceptable speeds. <img width="616" alt="Screenshot 2024-10-22 at 21 54 56" src="https://github.com/user-attachments/assets/5b927a6a-ec70-4b69-8c70-826fcaf9fd81">


* Optimize Vehicle Path: The vehicle path was updated to steer through the scenario without any issues. For that, waypoint angles and speed setting needed to be finetuned.

* Tracking & Logging: bjorn (-> Ian experiments with potential fix -> Success).
 This week, different solutions were tried to log and convert the bicycle data to csv, so that we can draw conclusions based on this data. According to Pavlo, our bicycle was not implemented in the Networking manager. Therefore, when trying to convert the binLog to csv, it would give an error, because it expected to get data from the car that we removed. However, we did not manage to add the bicycle to the Networking manager. Then, we looked into other ways to convert binLog to csv files. However, there are countless binLog file types. Therefore, it is impossible to convert the file in an online converter. This Friday during the class session, we tried it again based on Pavlo's inputs, but now the binLog files are not logged for the bicycle, so there is nothing to convert anymore. Maybe the best option now is to record different gameplays for the scenario, and analyse the video. Maybe we could even program visual effects for button presses so that we can track the cyclist's actions in the video. **Update**: This week (week 8) I (Ian) worked on this again and somehow got it working by removing an extra car and moving some things around. This seems to allow the data tracking for the bicycle. We can therefore (hopefully) show how we expect to gain data and insight from the persons reaction. One idea was also to use the rotation of the bike so that we can see when the bike has fallen over and therefore that the bike has been hit.


What still needs to be done on the weekend:
- Optimize Vehicle Path (Alex)
- Add trigger of AV waiting for cyclist to pass (Alex) > Team Activity
  This should be done on Wednesday and should be possible, otherwise we will just make it wait for quite a long time
- Record video > Team Activity
- Align on what we would like to show at demo day > Team Activity > Wednesday
- eHMI: Fix bugs, -> Align on what should be on it > should be done until Tuesday