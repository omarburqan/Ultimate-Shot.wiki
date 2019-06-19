Welcome to the Ultimate-Shot wiki!

This section is our personal diary. In this diary we will document our meetings(with and without Assaf), code improvments (based on commits), etc.

***
The following documentations are written retrospective as part of College demand to keep personal diary for the project.

### Date:29.7.18
We sent an email to Dan nirel describing the game in general and how each team can win so Mr Dan pointed us to some new things in the name such as each team collects points by doing tasks in the game and the team which collect more points he has more advantage to win, and the racing car and the weapon which the shooters uses can level up like less recoil... and more acceleration for the car for example.
after that Mr Dan asked us to make market exploration and we pointed a meeting by using Skype.

### Date 26.8.18
Market exploration was created,Me and my partner met to form the review and sent it to Mr Dan to view it there was a misunderstanding and we repeated the review one more again adding new games and how can we make this game by using GTA5 mod.

### Date 30.8.2018
It was the first time meeting with Mr Dan nirel by using Skype. and we discussed the game and the market exploration. and he asked us to create Requirements Document, and pointed a new meeting after a week.
and we completed טופס התנעה in jce moodle so Mr Dan can sign it.

### Date 5.9.2018
Me and My Partner create the Requirements Document and sent it to Mr Dan by email.

### Date 6.9.2018
it was a meeting with Mr Dan by Skype we discussed the Requirements Document and Mr Dan pointed us to some new things we can take advantage from it such as Unity asset store and a tutorial in YouTube to make a game like GTA.
and he asked us to do some tasks in unity engine such as the multiplayer thing and the character which will be used and the package of racing cars which we will use in the game.

### Date 20.9.2018
we met with Mr Dan discussed the problems we met in the multiplayer and we showed him the character and its movement and animations.
Mr Dan asked to some new tasks such a repository in git-hub and a project Diary to do until the next meeting which was pointed to 16.10.18 and then it was delayed to 6.11.18.

### Date 25.9.2018
we started working with the code by using unity engine first of all we started with the character properties and multiplayer,such as game manager and input controller,and its events.

### Date 27.9.2018 
we used [Mixamo](https://www.mixamo.com/#/?page=1&type=Character) and downloaded a character. and implemented it in unity engine, after that we started scripting some normal thing like trasform up and down in Y axis  to check if multiplayer is 
still working fine 

### Date 1.10.2018 
first: we connected the main player which will follow the player in the game to player that was download from [Mixamo](https://www.mixamo.com/#/?page=1&type=Character).
second: start scripting the character movement and it's animation,

### Date 3.10.2018 
we finish checking the multiplayer syncing after scripting some code for movement and camera and verified that it still smooth sync whether it is LAN OR WAN.
this was made in order to know whether the code that was written is taking much Time complexity or not 

### Date 6.10.2018 
we started working on the special power that the shooter will have in game and though about using a fly power so he can fly and follow the cars.
so we implented a fly animation for the character and started scripting C# code for flying.

### Date 9.10.2018 
we used a Network-Animator component which is in unity engine in order to sync every animation to all players correct .

### Date 12.10.2018
implented some new Animation for the game player in order to use it.
so we used the Aim Animation to make the player aim when he want to shot.

### Date 15.10.2018
we implemented the [Unity Network Lobby](https://assetstore.unity.com/packages/essentials/network-lobby-41836) and we still working to edit as we want.
![Network Lobby](https://raw.githubusercontent.com/omarburqan/Ultimate-Shot/master/Images/lobby.png)

### Date 20.10.2018
we choose a package  from the unity asset store for the cars [Realistic Car Controller (https://assetstore.unity.com/packages/tools/physics/realistic-car-controller-16296)
and used the Main car inside the game and checked that everything is working fine.

### Date 25.10.2018
Still learning unity custom HUD so we can edit  Network Lobby according to the requirement of the game.

### Date 1.11.2018
Network lobby was edited succesfully.
![Choose your player ](https://raw.githubusercontent.com/omarburqan/Ultimate-Shot/master/Images/changing-to-driver.png)

### Date 6.11.2018
we edited טופס הצעה because Mr Dan showed us some mistakes . 

### Date 10.11.2018 
started scripting some new code in the network lobby in order to take the player input to spawn the correct game player he want to play with (Driver Or Shooter).
![in-game](https://raw.githubusercontent.com/omarburqan/Ultimate-Shot/master/Images/in-game.png)

### Date 13.11.2018
working on the shooting system and guns for player.

### Date 15.11.2018 
implemented [Modern Weapons Package](https://assetstore.unity.com/packages/3d/props/guns/modern-weapons-pack-14233)

### Date 18.11.2018 
Scripting the [WeaponScript](https://github.com/omarburqan/Ultimate-Shot/blob/master/WeaponScripts/InteractiveWeapon.cs) and it's properties for Example:
* Weapon shot sound when dropping picking reloading
* srpite to show on screen HUD.
* Damage of one shot, recoilAngle.
* Weapon Mode.
* totalBullets, Magazine bullets, ..etc

### Date 21.11.2018 
Working on the interact between the player and Weapon when picking up or dropping the gun.
and syncing everything to all client in the correct way. 
 
### Date 25.11.2018 
we finished the shooting system for the character and now we are working on testing that everything is work perfect in the multiplayer mode (because we found a bug in pick up weapon when there is more than 3 player).

### Date 27.11.2018 
me and my partner discussed about working on game by which how can we distribute the work and what should each one of us do.

### Date 3.12.2018
it was a meeting with Mr Dan we discussed  some subjects about the game and multiplayer and we talked about the map and race track, we talked about the shooting system and weapon pickup bug and how can we fix it by using Command RPC in C#(to send to the server each movement the player do), and also talked about the Profiler in unity engine and we saw how the FPS is distributed and how much each script consume.
### a meeting was decided to 18.12.2018

### Date 10.12.2018 
we added a simple map and a track for the game and decided to make checkpoints for the race. 
and started scripting CheckPointScript for the car in order to deal with the checkpoints.

### Date 13.12.2018
checkpoints was added successfully to the race of the  game.

### Date 16.12.2018 
shooting system was edited to work on more than 3 player(but still working on syncing each movement to every clients).

### Date 18.12.2018
our meeting with Mr Dan had a place on this date and we talked about the development of the game and how can we fix the bug that we had and new meeting was appointed on 13.1.2019.
he also asked us to do some new tasks we are working on it until the next meeting

### Date 20.12.2018
syncing information about adding weapon and dropping between every client is done successfully now working on reloading and shooting.

### Date 23.12.2018 
syncing information about shooting(with sound for shooting) and changing weapon (active/not) and reloading was added successfully .

### Date 25.12.2018 
learned to shoot with ray-cast and making a health manager for players when they get shot now working on making it multiplayer still there is a bug in ray-cast for multiplayer.

### Date 29.12.2018
finished the health  manager for the shooters and a death animation was added successfully

### Date 3.1.2018 -- 7.1.2018
by using the raycast each player when he shoots another player (driver or shooter) he tells the server for example:
player1 shots player2 so the server can use the TakeDamage Method in Healthmanager scripts and reduces the healthpoints.
and if the player died the server will increase the Score for the killer player.
 
### Date 12.1.2019 
finished the health manager for the drivers and some effects for car health was added successfully

### Date 4.1.2019
scripting the game manager so i control the status of the game for each player(kills,score,checkpoints, score)
when the cars finished the first group of checkpoints it will be appear some new checkpoints to be done in the same Lap.

### Date 7.1.2019
finished making the Rag-doll for the character when gets hit by a car (car run over Players)
 
### Date 9.1.2019
i made a new lap for the race in the same map.

### Date 10-1-2019 --- 19-1-2019
we had a final project for Android course so we were busy and didn't work on unity.

### Date 20-1-2019
Added a new maps for the game which will be chosen randomly by the Game-Manager.
added score-UserInterface for shooter and drivers when he kills or destroy other players.

### Date 23-1-2019 
Player User-Interface for health-bars added successfully 

### Date 25-1-2019 
each player can specify the team he want to play with he we prevented friendly fire 

### Date 27-1-2019 
made a scoreboard for all players so everyone can see his score and team mate score and all players status Dead or Alive.
![](https://github.com/omarburqan/Ultimate-Shot/blob/master/Images/Score.png)

### Date 29-1-2019 
Edited the Network Lobby so :
* each player  has a different color so in scoreboard the font will be colored with the color that he chooses 
* each player can write a nickname for him.
* this NickName will appear in Scoreboard for all players.
* each player can choose his tasks Driver or Shooter and which team he want to play with.
![Room](https://raw.githubusercontent.com/omarburqan/Ultimate-Shot/master/Images/Lobby2.png)

### Date 30-1-2019 
adding Name-plates for players. so each player will know who is his partner.
![](https://raw.githubusercontent.com/omarburqan/Ultimate-Shot/master/Images/teams.jpg)

### Date 1-02-2019 
adding rules for the game in order to change laps or if team mate died 

### Date 3-02-2019 Meeting with Mr Dan 
we talked about the status of the project(game) and discussed about UML diagrams and program checks(בדיקות תוכנה) and results for Version A.
we discussed about the video for Version A 

### Date 6-02-2019
added a limit for the maps in the game so the players cant go outside the map .

### Date 10-02-2019 
fixing some bugs we found when a car ran over a player .

### Date 15-02-2019 
creating the video for Version A and it's report .

### Date 18-02-2019 
fixing the video and the report according to Mr Dan Niral notes .

### Date 20-2-2019 --- 18-3-2019
we were busy due to Exams for the college , so we didn't work on our project.

### Date 19-3-2019
fixing a bug when the driver ran over other players .

### Date 20-3-2019 
adding some new Maps due to make racing levels so after the end of each map new map will be loaded and the race will continue with some new development for shooter and driver.

### Date 22-3-2019 
each checkpoint the driver pass his team mate will know where he is by disabling each checkpoint that the driver passed in.

### Date 25-3-2019
count down panel when first driver reach last checkpoint in a certain map in order to give a short time to the end of the race if not a new map will loaded without end for other players. and new race will start but the same score will continue.

### Date 1-4-2019
weapon and car upgrade when each level starts 

### Date 5-4-2019 
adding new weapons (Sniper Rifle) with scope aim, adding new car to the game 

### Date 9-4-2019
adding fly limits for the shooter and adding shield for cars in order to protect it.

### Date 13-4-2019
implement new package of power up in order to use it on the map.

### Date 19-4-2019
creating colliders for the new maps in order to protect the players from falling under ground. with using Blender and some Code in Scripts [CreateColliders](https://github.com/omarburqan/Ultimate-Shot/blob/master/OtherScripts/CreateColliders.cs)

### Date 25-4-2019
adding new scripts to place powers up on the race track in a random way. script name [PlacePowerUps](https://github.com/omarburqan/Ultimate-Shot/blob/master/OtherScripts/placePowerUps.cs)

### Date 29-4-2019 
adding functions when each player hits the power up (restore health,fly points,defense , shot for car)


### Date 5-5-2019
adding more power up to the game and it's function (plazma "less control",a ball to interrupt the car speed)

### Date 13-05-2019
fixing some bug in the new maps colliders

### Date 21-5-2019
submission of beta report to review by Mr Dan 

### Date 30-5-2019
Complete the project , except for few bug or UI fix 

### Date  6-6-2019 
Submission the final report to review by Mr Dan 

### Date 13-6-2019
Submission the Video of beta to Mr Dan 

### Date 20-6-2019
Submission the power point slides of the presentation to Mr Dan

### Date 27-06-2019
The final report and video are ready (complete)

### Date 30-6-2019
Submission the final report and video to Mr Assaf 

### Date 8-7-2019
the final presentation (Examination)

### Date 18-7-2019 
presentation of the project



