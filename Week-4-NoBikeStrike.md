**- Data Logging (Done)**
A Matlab script is made to plot the recorded data during the game (positions, speeds, rotations, etc.). To plot these things, the BinLog file needs to be converted to a csv by starting the game and choosing "Convert log to csv". The name of the csv file then needs to be inputted in the script, and plots are made. 
![fig](https://github.com/user-attachments/assets/60c3dd81-40ff-4c5a-b459-0a3569082ed9)

So far, the non-numerical data cannot be plotted yet (blinkers_on, eye_contact, front_lights, etc.). Since it will be useful to have the data of the HMI-display of the AV, we are trying to make this work as well.

     - Data Logging -> Import -> Automate plots -> Eye-Contact / Indicator / Lights (non-numerical data)

<br>

** Camera views (done) **

<br>

**- Scenario Building**
     - Woonerf Situation: > Narrow street (AV and cyclist cannot pass, but there is gap for the AV between parked cars; -> How does the AV indicate that it will evade the cyclist there)
     - Build Woonerf Situation: The Woonerf Scenario was built in a regular street, with changed street surface materials, and stationary cars placed on the street. Next up will be a test of waypoints for the AV. The initial scenario with the bike lanes was disregarded in favor of this new situation. We believe that this scenario will focus on the time-critical characteristic better.

<img width="617" alt="Screenshot 2024-10-04 at 15 19 30" src="https://github.com/user-attachments/assets/c0f5cab8-aaba-48b3-873d-b70df186af42">

<br>

**AV messages -> currently shown manually**
-> How to add and display different images ( Rohan )

**- Issue: Making bikes visible (ToDo) -> Ian**

- Things going wrong in our project


