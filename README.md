# Cool-OS

so I was messing around with project ideas and design and thought what if I made a fake operating system. thats basically this is, 
it is a web playable means it will run on your browser no need of any setup or commands to run.

<img width="1835" height="863" alt="image" src="https://github.com/user-attachments/assets/e205ff6c-eafc-4d67-b648-1da4ba4b52b4" />

# What is this

its a browser-based OS simulation thing with 6 apps in it. boots up with a loading screen, drops you into a menu, and you can open little windows for each module. the whole vibe is cream/mustard/charcoal with pops of red, green and teal; very art deco meets brutalism or whatever. also has a cyberpunk night mode if thats more your thing.

<img width="1835" height="863" alt="image" src="https://github.com/user-attachments/assets/c6bdb3a1-6e37-41af-9567-e1cafed5d0b2" />

# Modules

This a notepad that saves to localStorage. write something, hit commit, it timestamps it and stores it. basically a repo for your thoughts i guess

<img width="1845" height="867" alt="image" src="https://github.com/user-attachments/assets/7a271b1c-3001-4c9f-999e-4e0517812a6e" />


Chrono is a pomodoro timer. looks ridiculous because i gave it this pop-art style display with a giant font and hot pink shadow. start, pause, reset. beeps when its done

<img width="1840" height="858" alt="image" src="https://github.com/user-attachments/assets/9d038e60-d485-4fd1-ad5d-74eb579288e5" />

Parameters is where you can switch themes. swiss day is the default cream look, cyberpunk night flips everything to dark with green and pink. the toggle button is the only setting.

<img width="1837" height="861" alt="image" src="https://github.com/user-attachments/assets/8778be96-8ec4-49fa-9f2a-e5b4aef71c3b" />
<img width="1811" height="842" alt="image" src="https://github.com/user-attachments/assets/392e324b-fedd-482a-a6d0-54bb31569c2c" />

Not spoiling the moodboard here cuz that one is fun. you check some boxes (geometric, neon, swiss) and hit generate and it scatters random colored blocks across a canvas. you can then set it as your wallpaper. the wallpaper actually persists if you refresh which i thought was neat n cool ofc.

The Gallery does pretty much nothing, just fake folder icons that all say corrupted or access denied except one that says welcome admin. just a little easter egg

<img width="1836" height="852" alt="image" src="https://github.com/user-attachments/assets/79012ae2-fbc7-4f02-bc45-ce59f22780fd" />

And finally Arcade is the chrome dino like game but we have dog alpha male dog, and instead of cactus we have walls, and instead of birds we have female dog lawl cause he is an alpha male dog faaaahhhh. i re-made it with emojis for the dino and cacti and birds. spacebar to jump, score counter. So yea a lil fun thing to try i guess.

<img width="1828" height="863" alt="image" src="https://github.com/user-attachments/assets/63898b3c-8a75-4e76-93d2-951fa3b9ec2d" />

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

used ai to help debug the wallpaper layering bug and the collision detection in the dino game and help find typos.

