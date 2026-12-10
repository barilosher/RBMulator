# RBMulator
- Here, you can find the instructions to build your own copy of a PS1 game on Roblox Studio.
- Just to clarify, I use AI. I know some things about this code, but not all. This code is NOT MINE, and I'm familiar with everything the AI ruins... but... io wanted to lay down a basic foundation so that someone who's bored can have some fun with it xd
##  FIRST STEP: LANGUAGE
- Most of the code is already in Spanish; just translate whatever you don't understand. In any case, I'll explain in simple terms what to do at each step.
# YOU NEED PYTHON 3!
##  SECOND STEP: PREPARE THE ENVIRONMENT
- I recommend creating your own folder to organize all of this. In that folder, you'll extract everything from the ZIP file you downloaded from the releases page.
Now, go to the directory where you want to set up your game, and you'll need to copy the “PS1VMRBM” file into the replicatedstorage folder. I use Linux, so I prefer to do this one file at a time, but if you're on Windows (the environment for which it was created), you can upload everything at once if you want. It should look something like this:

![img1](https://media.discordapp.net/attachments/1330980084755988620/1580384792338366537/image.png?ex=6b1b4788&is=6b19f608&hm=e1ee53af8c39a296e529079b4e2687bc830fbd8333f2cae7212a44d456372995&format=webp&quality=lossless&width=256&height=244)

- After that, you'll need to do the same with the second file, but in StarterPlayerScripts. It should look something like this:

![img2](https://media.discordapp.net/attachments/1330980084755988620/1580384792636166297/image.png?ex=6b1b4788&is=6b19f608&hm=153bea65081c004edaa2cb1f31ed7e4f75d07925f8daba34eaa8b7760f79274f&format=webp&quality=lossless&width=192&height=96)

- Ok! We have the bases, now, How i import my game?
This part is a little complicated, so pay attention:
You need to go to the folder where everything is stored—both your PS1 game and your files. First, you’ll need to use the file extractor called “ps1iso_extract.” As far as I know, it supports all file types. Correct me if I’m wrong. This same tool is used with the command I’ll provide below.
After extracting the game, you’ll need to use the file extractor to convert the files into a format that Roblox can read. This uses the other command I’ve provided below the first one:

Windows (PowerShell / CMD):

```py ps1iso_extract.py "C:\Games\YOURGAME.cue" salida -x "*.str" -x "*.xa"```

```py ps1_a_roblox.py salida roblox -x "*.str" -x "*.xa"```

Linux (Terminal on your folder):

```python ps1_a_roblox.py salida/ roblox/```

```python ps1_a_roblox.py salida/ roblox/ --budget-mb 80 -x "*.str" -x "*.xa"```


- Okay, you now have the extracted files ready to upload to Roblox. (I'll be honest with you... just go by with what i left in the PowerShell command; I'm not really sure where the Windows files will end up... I recommend using Linux for this!) Now, go to your studio, and into the ReplicatedStorage do the same thing that you just do with the initial files (It should leave you some files like this and create folders like this):

![img3](https://media.discordapp.net/attachments/1330980084755988620/1580388469266587840/image.png?ex=6b1b4af5&is=6b19f975&hm=0224aae88a4f59d0584144251729a0facc5ef0f5a517acbcf072d290e7d0c474&format=webp&quality=lossless&width=384&height=100)

![img4](https://media.discordapp.net/attachments/1330980084755988620/1580388635872731310/image.png?ex=6b1b4b1c&is=6b19f99c&hm=a76f6c69cedb9b44c71fd738495822cb174c490b9d6a614d868588d41638611c&format=webp&quality=lossless&width=128&height=117)

- And, if you followed the steps correctly (AND YOU PROBABLY CHANGED A LOT OF WHAT I EXPLAINED AND DID), you'll be able to run a PS1 game on Roblo with UNBELIEVABLY POOR performance!
Seriously though, feel free to change whatever you want in this. Add things, modify it; I don't care. Every last detail it's yours (I hope you don't hate it XD) :D

- Follow me on x to more... advances?: https://x.com/barilosher_bl
- If this goes anywhere, I'll probably make a video explaining how to download everything (in Spanish and English): https://www.youtube.com/@Barilosher
