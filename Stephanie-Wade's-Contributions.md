For this project, I was in charge of creating voice commands that would control the operation of the system. I also wrote the part of the code that controls the speaker when the command "set the mood" is spoken. A more detailed description of the EasyVR shield and module functionality can be found at https://github.com/wadesc/AutoLight---ECE-387-Final-Project/wiki/How-it-Works

## Voice Commands
The EasyVR Commander software is used to create voice commands. The commands I created were speaker dependent, but commands that are speaker independent can also be created so that multiple people can use the system. An image of the main window of the software is shown below:

![](http://i.imgur.com/wJvab2C.png)

The type of commands I created are group commands, which are user-defined speaker dependent commands. When EasyVR Commander connects to the module, it reads back all the user-defined commands and groups, which are stored into the EasyVR module non-volatile memory. 

## Music
We wanted to add a fun part to our project, so we decided to have the piezo speaker play Marvin Gaye's "Let's Get It On" when the command "set the mood" is spoken. I was in charge of making this melody play, which took a bit of research and musical knowledge. The code is show below:

![](http://i.imgur.com/DFACFS0.png)

First, an array of notes is created, called "melody". I had to determine which notes should be played. Another array called "noteDurations" contains integers that represent the duration of each note. The for loop plays through each note sequentially and for the time specified.