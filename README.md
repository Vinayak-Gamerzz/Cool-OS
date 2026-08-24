# MIDNIGHT-OS

so I was messing around with project ideas and design and thought, what if I made a fake operating system for those random 3am coding sessions when you're just sitting there building stuff alone.

<img src="IMAGE 1.png">

that's basically what Midnight OS is.

it's a web-playable fake operating system that runs directly in your browser. no setup, no commands, no installation. just open it and boot it up.

# What is this

Midnight OS is a browser-based fake operating system built for those random 3am coding sessions when you're sitting alone and just want something fun running alongside your work.

it boots with its own loading screen, drops you into the main OS interface, and lets you open draggable windows for different modules.
the main visual style is a dark charcoal interface with muted gold, orange, sage and teal accents. there's also a cyberpunk-style mode for when you want something even more neon and chaotic. the whole thing is meant to feel somewhere between a fake desktop environment, a late-night developer dashboard and a weird little computer that probably shouldn't exist.

<img src="IMAGE 1.png">

# Modules

This a notepad that saves to localStorage. write something, hit commit, it timestamps it and stores it. basically a repo for your thoughts i guess

<img src="files.png">

POMODORO is a pomodoro timer. it has a big pop-art style timer with start/pause and reset controls, because apparently even a fake OS needs to tell you to stop staring at your code and actually focus. beeps when its done

<img src="POMODORO.png">

Settings is where you can switch themes. the main theme is the dark Midnight interface, with a cyberpunk night mode available as an alternate style. the toggle button is the only setting.

<img src="IMAGE 1.png">
<img src="CYBER.png">

Not spoiling the wallpaper here cuz that one is fun. you check some boxes (geometric, neon, swiss) and hit generate and it scatters random colored blocks across a canvas. you can then set it as your wallpaper. the wallpaper actually persists if you refresh which i thought was neat n cool ofc.

The Gallery does pretty much nothing, just fake folder icons that all say corrupted or access denied except one that says welcome admin. just a little easter egg

<img src="GALLERY.png">

Arcade is the chrome dino like game but we have dog alpha male dog, and instead of cactus we have walls, and instead of birds we have female dog lawl cause he is an alpha male dog faaaahhhh. i re-made it with emojis for the dino and cacti and birds. spacebar to jump, score counter. So yea a lil fun thing to try i guess.

<img src="ARCADE.png">

Terminal is just a small coder where you can give it commands and it'll response accordingly it's hardcoded the response and the cmd's so you can only use it but it's cooll

<img src="TERMINAL.png">

And Finally Midnight Video, it is basically the OS's own little video platform like youtube but it's not connected to any API or anything the videos are hardcoded and you can only see those 

<img src="YOUTUBE.png">

P.S: Don't watch those videos at 3AM!!

# how i built it

no frameworks just html/css/js. the window is draggable with mousedown events on the header. each app rewrites the innerHTML of a shared window div. the theme toggle slaps a class on the body and css cascading does the rest.

the mood board generates divs at random grid positions which is probably a stupid way to do it but it works. sounds are web audio api oscillators, no audio files. dino game runs on css animations with a 10ms interval checking for collision.

took me a while to get the wallpaper layering right because the generated art div was overlapping stuff weirdly. had to mess with z-index and positioning for a bit, but it came out good.

# stuff i used

vanilla js
html5 canvas and css
web audio api
localStorage for saving logs and wallpaper

# ai use

used ai to help debug the wallpaper layering bug and the collision detection in the dino game, help find typos and in making our OS's own youtube :DDD