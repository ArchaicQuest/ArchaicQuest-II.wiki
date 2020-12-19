# Getting Started

This guide will help you download and setup ArchaicQuestII to work locally for the first time.

ArchaicQuest II consists of 3 projects shown in the table below. Each project needs to be downloaded.

| Project                                                                                     | Description                                                                                                               |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| [ArchaicQuest II](https://github.com/ArchaicQuest/ArchaicQuest-II)                          | C# game engine, contains the web API for the admin tool and the SignalR hub for the web socket connections to the client. |
| [ArchaicQuest II - Admin tool](https://github.com/ArchaicQuest/ArchaicQuest-II-Web-Admin)   | Angular 8+ web admin, allows creation and management of your MUD world.                                                   |
| [ArchaicQuest II - Game Client](https://github.com/ArchaicQuest/ArchaicQuest-II-Web-Client) | Angular 8+ web client for connecting to the game and playing with others.                                                 |

## ArchaicQuest II - C# Codebase (https://github.com/ArchaicQuest/ArchaicQuest-II)

This project handles the API endpoints for the Admin tool and the web client. It's also where the game logic resides and the SignalR hub for the web socket connections to the client.

The project is written in C# using .net core 3.1 so will work on unix and windows machines. It uses an embedded database called Lite.db so no need to download/install a database engine.

### Prerequisites 
- Download & install [.net core 3.1](https://dotnet.microsoft.com/download/dotnet-core/3.1)

### Running the project on Windows

In Visual Studio 2019 just hit the IIS Express start button. The default project is the API project which will be built and run and connects to the other projects in the repo. There is no output to say it's running.

### Running the project on UNIX / VSC

In Visual Studio Code or any console you can start the project by typing:

 `dotnet run -p ArchaicQuestII.API/ArchaicQuestII.API.csproj`

The default project is the API project which will be built and run and connects to the other projects in the repo. 

The terminal will display something like this once it's running
```
Hosting environment: Development
Content root path: C:\Development\ArchaicQuest-II\ArchaicQuestII.API
Now listening on: http://[::]:62640
Application started. Press Ctrl+C to shut down.
time loop
time loop
time loop
time loop
time loop
combat loop
```

### Project structure Overview

Excluding tests there are 3 projects

- API
- DataAccess
- GameLogic

### API
This is the startup project, everything under controllers are the API endpoints for the admin tool or the web client for player creation. 
Entities, helpers and services is just for the API authentication.
Startup.cs does a lot of setting up such as the game loops and seeding the DB on first run.

`StartUp.cs` is one of the most used files in this solution as it's where the interfaces are defined and the database is seeded only on the first run.

**Currently we seed a collection of:**
 - Alignments (D&D-esque alignments)
 - Skills, Core skills are required to code the combat, They probably could be easily renamed to represent a sci-fi/Cyber punk mud instead of fantasy if you wish.
 - Attack types (Punch, pound, Bite etc), see above
 - Races (Fantasy races like elf's, Dwarves, humans etc)
 - Status (Sitting, standing, sleeping, etc)
 - Classes (Fighter, Mage, Cleric, Thief)
 - Config, default settings for the MUD
 - Socials, 380+ found in socials.txt

**After seeding the Database we cache all the required data in memory in concurrent Dictionaries:**
- Skills / Spells
- Quests
- Map data
- Socials
- All rooms including updating mobs to make sure they have the correct skills. If you update a skill you don't want to update every mob instance. The method `AddSkillsToMobs` takes care of that

### GameLogic
This is the project that's all to do with the MUD. The folder structure should be self explanatory. The best place to start is `commands.cs` to see what classes are used in the commands and how it works. 
The next important file is the `gameHub.cs` this is the signlar hub for the endpoints for the frontend to send and receive events in the game client.


### Data Access
This project just makes DB related tasks simple. If you need a new table you have to add the new enum to the Collections enum list and to the GetCollectionName switch. 

```
        /// <summary>
        /// DB methods require a collection name
        /// to avoid errors due to typos, collection names
        /// are managed by the collections enum
        /// </summary>
        public enum Collections
        {
            Account,
            Alignment,
            Area,
            AttackType,
            Class,
            Items,
            Mobs,
            ...
        }

       private static string GetCollectionName(Collections collectionName)
        {
            return collectionName switch
            {
                Collections.Alignment => "Alignment",
                Collections.Account => "Account",
                Collections.Area => "Area",
                Collections.AttackType => "AttackType",
                Collections.Class => "Class",
                Collections.Items => "Items",
                Collections.Mobs => "Mobs",
  =             ...
                _ => "error",
            };
        }
```
The Database is LiteDb, mainly because I don't want to pay for a SQL or NOSQL DB :) 

With the C# project running lets download and install the admin tool, this step is required first as we have to build the first room before connecting to the game.

## ArchaicQuest II - Web Admin Tool

The Admin tool is built with Angular 8+ so knowledge of Angular is required if you're planing to modify it. I started this project when I was learning Angular myself so there are places where different ways to pass data have been used such as using NGRX, passing data through @inputs or using eventemitters this is done on purpose. Recent contributions have moved away from NGRX as keeping it simple with RXJS and services are enough and faster to develop.

### Prerequisites 
- Download & install [node.js](https://nodejs.org/en/download/)
- run `npm install -g @angular/cli`
- in a console open the folder where you downloaded the repo and run `npm install`
  
once the packages have installed run the project like so `npm start`

When it has finished compiling navigate to [http://localhost:1337](http://localhost:1337)
```
...
chunk {vendor} vendor.js, vendor.js.map (vendor) 4.61 MB [initial] [rendered]
Date: 2020-12-17T22:48:26.921Z - Hash: e356156adfb1af292dd3 - Time: 71568ms
** Angular Live Development Server is listening on localhost:1337, open your browser on http://localhost:1337/ **
: Compiled successfully.
```
You should be greeted with the login screen below.

![ArchaicQuest admin login screen](https://i.imgur.com/gQqeI5h.png)

The default login details are:
| Username | password |
| -------- | -------- |
| admin    | admin    |

I'm assuming this site is running on your local machine when I say the first thing you should do is create your first area and room but if you ever upload this please change your password. Which will be covered in a more in depth guide.

### Creating your first area

The game client will crash if you try to connect before creating a room. A slight flaw in not having a default basic room that gets seeded to the DB but it's easily solved.

Click the menu icon top left and click `Areas` then click `Create Area`

![create MUD area](https://i.imgur.com/hSDooe0.png)

On this page enter a title and description for your area then hit `Save Area`

Once saved click on `View Areas` found under the `Areas` accordion. The view area page shows a lists of all areas

![list of MUD areas](https://i.imgur.com/zPNY6w6.png)

Click on `View` to be taken to the room layout page where you can visually see the connecting rooms and start building.

On this page click on an `add room` tile to be taken to the add room page

![MUD building](https://i.imgur.com/Wd7H8E2.png)

As you add more rooms the room layout view will automatically expand as you get closer to the edge.

The arrows show the exits:
- A single arrow shows a one way room
- A two-way arrow shows a connecting room
- A red arrow shows the exit is broken as it connects to a non existent room

Creating exits that break can only be done on purpose as the exit module only allows exits to neighboring rooms unless you check the override and supplier your own coordinates and area id if the exit goes to another area.

Area id is found in the URL `/world/area/2` the id is 2 in this case.

### Adding a room

Example of the room screen:
![MUD Room](https://cdn.discordapp.com/attachments/660365544377155604/764419912088420352/editRoom.PNG)

On the right hand side there is an example of what the room will look like in the game client.

Underneath the exits are the examples for `room objects` Room objects are used to add extra descriptions to the game without actually added an item to the room. If you want to add extra descriptions to anything that's described in the room then do it here.

You can combine room objects and items for example a room object might add extra descriptions to a bed that hints underneath the covers the outline of a sword is seen.

As the builder when you add an item to the room you can make it totally hidden so it's only known about if the player reads the descriptions.

so when the player tries `get sword bed` they will be awarded with a sword. also in this case the bed would have to be a hidden container with a sword inside.

To add items & mobs is self explanatory but you need to add some before they appear in the autocomplete dropdown

![Add MUD room exits](https://i.imgur.com/ERFGsVu.png)
As you see above the exit section has all invalid exits disabled except for the `South` exit that is black and enabled. The yellow one is an exit that has been added.

To override the restriction click the checkbox. `Allow invalid exits`

Once you are happy with your room click on `Save Room`.

If the project is running this room won't be visible until you click on `Clear Cache` under the Areas accordion. Any changes you make you must click this to refresh the cache on the server. 

Now it's time to head over to the client.


## ArchaicQuest II - Web Client

coming soon
