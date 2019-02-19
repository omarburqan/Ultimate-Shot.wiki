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

we continued working on the player movement and its camera movement.

### Date 28.9.2018

we though about the main character in the game which its the shooter(person) .

### Date 1.10.2018 

we finished the multiplayer and checked that it is smooth sync when syncing whether it is LAN OR WAN

### Date 2.10.2018

we used Mixamo and downloaded a character and its animation and we implemented it in unity engine.

### Date 4.10.2018

we worked on the player movement and it's basic behavior 

### Date 6.10.2018 

we implemented a script on the character so the character will have a super power which is fly-behavior,the shooter person which the player control will have an advantage of fly.

### Date 10.10.2018

we attached an aim to player so he can use it when he want to shot.

### Date 15.10.2018
we implemented the network lobby manager and we still working to edit as we want.

### Date 20.10.2018

we chose a package to implement from the unity asset store for the cars which will be used in the game which we will work on it after we finish the edition of the network lobby manager so each player can choose which team he want to play with and the type of player (shooter,drive)

### Date 1.11.2018

Still learning unity custom HUD so we can finish the lobby manager .

### Date 6.11.2018
we edited טופס הצעה because Mr Dan showed us some mistakes . 

### Date 10.11.2018 
we finished the lobby manager so each player can join the game with game prefab which he choose.

### Date 17.11.2018 
we made the character cover system by walls or anything else in the map. 

### Date 21.11.2018
finally we could implement the package of unity asset store for car controller and some other prefabs of cars and we worked on spawning it in the multiplayer mode.

### Date 25.11.2018 
we finished the shooting system for the character and now we are working on testing that everything is work perfect in the multiplayer mode (because we found a bug in pick up weapon when there is more than 1 player) 

### Date 27.11.2018 
me and my partner discussed about working on game by which how can we distribute the work and what should each one of us do.

### Date 3.12.2018
it was a meeting with Mr Dan we discussed  some subjects about the game and multiplayer and we talked about the map and race track, we talked about the shooting system and weapon pickup bug and how can we fix it by using Command RPC in C#(to send to the server each movement the player do), and also talked about the Profiler in unity engine and we saw how the FPS is distributed and how much each script consume.
### a meeting was decided to 18.12.2018

### Date 10.12.2018 
we added a simple map and a track for the game and decided to make checkpoints for the race. 

### Date 16.12.2018 
checkpoints was added successfully to the race of the  game.
shooting system was edited to work on more than 1 player(but still working on syncing each movement to every clients).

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

### Date 12.1.2019 
finished the health manager for the drivers and some effects for car health was added successfully

### Date 4.1.2019
scripting the game manager so i control the status of the game for each player(kills,score,checkpoints score)

### Date 7.1.2019
finished making the Rag-doll for the character when gets hit by a car (car run over Players)
 
### Date 9.1.2019
i made a new lap for the race in the same map.

### Date 10-1-2019 --- 19-1-2019
we had a final project for Android course so we were busy and didn't work on unity.

### Date 20-1-2019
Added a new maps for the game which will be chosen randomly by the Game-Manager.
added score for shooter and drivers when he kills or destroy other players.

### Date 23-1-2019 
Player User-Interface for health-bars added successfully 

### Date 25-1-2019 
each player can specify the team he want to play with he we prevented friendly fire 

### Date 27-1-2019 
made a scoreboard for all players so everyone can see his score and team mate score and all players. 

### Date 29-1-2019 
each player  has a different color so in scoreboard the font will be colored with the color that he chooses 
each player can write a nickname for him so he can know with who he is playing .

### Date 30-1-2019 
adding Name-plates for players. so each player will know who is his partner.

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

