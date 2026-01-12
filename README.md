This scoreboard was designed to be simple to run, with little prior computer skills or even prior knowledge of derby. It is **not** intended as a replacement for CRG, and does not contain the same level of complexity. It is intended to be something anyone can learn in five minutes, for those scrims/games where you struggle to find an SBO, so you can still have visible clocks and scores. 

> Using this scoreboard requires you to open a local html host, so you will need to be able to access a terminal. It has only been tested on macOS, but is simple enough with few dependencies that it should run on Windows/Linux as well. 

Installation and running in 5 minutes or less with minimal computer skills (hopefully!)


 - Download operator.html and scoreboard.html to the same folder
 - Open your terminal app of choice, navigate to where you have saved the files, start the local host using the following lines of code:
 `cd /path/to/your/folder`
 `python -m http.server 8000`
 (If `python` does not work, try `python3 -m http.server 8000` instead.)
 
 - Open both operator.html and scoreboard.html in your browser of choice by navigating to http://localhost:8000/operator.html and http://localhost:8000/scoreboard.html if you've used the exact lines above.
 - Drag the scoreboard display to your projector output
 - Enter team names in the fields indicated in operator.html, and hit start game! Points are changed, and time outs are activated using the buttons in the operator panel: they do exactly what they say they will. Left alone, it will automatically run through the standard 2 minute jam, 30s line up time cycle. 
> This was developed to combat a common issue in my geographic area for derby where the only two people capable of operating a scoreboard are usually required to be HNSO and HR. The scoreboard operator is frequently whoever's partner/friend/family member gets suckered into doing it. I have no intention to make it as complex as CRG, and add all that extra functionality. The aim here is ease of use. That being said, if you find any bugs please let me know, I do want it to work reliably! (I am planning to add a more in-depth operating guide for complete beginners to derby with the officials' hand signals soon.)
