# Instructions for using code examples

Recommended for ages 10-14.

This is intended to be a led full-day workshop (6 hours including breaks). Recommended to work with a facilitator, but interested students may also be able to figure it all out themselves.

## 1_scroll.py

* First program: plug in USB and micro:bit, open Mu editor, load “1_scroll.py” from USB, flash micro:bit
* Ask participants to change code to put their name in: “Hello, my name is ******”
* Explain features of micro:bit (reset, buttons, LEDs, accelerometer, bluetooth, power, low voltage)

## 2_blink.py

* Load the program “2_blink.py”
* Flash micro:bit
* Look over code - set of step-by-step instructions, what does the computer expect?
* Ask participants to try changing some of the code
* CAREFUL: we have to watch out for how the code is formatted, watch out for indents, spaces, extra symbols, every character is important to the computer!
* What numbers are related to the LED blink speed?
* What number affects the brightness?
* Explain variables
* Challenge: How do you make the LED blink at a different location?
* Explain co-ordinates (relate to Minecraft, draw on board, get up and move around)
* How could you make multiple LEDs blink? 
* Can you make three different LEDs blinking at different brightness? What about different speeds?

## 3_button_face.py

* Load the program “3_button_face.py” (demonstrates buttons and if/elif/else logic)
* Flash micro:bit
* How could we show a different image?
* Exercise: change image (use dropdown after typing Image.____)
* Brief explanation of comparisons and conditionals, explain using if statement with comparisons (> and <)
* What could you do to show a different image if both buttons are pressed?

## 4_button_press_game.py

(note full code is in the `extra/` folder)

* Load the program “4_button_press_game.py”
* Have participants enter the following code: 
```
sleep(5000)
display.scroll(str(button_a.get_presses())) 
```
* Flash micro:bit
* Play the game
* How could we add a countdown? Add code to count 3, 2, 1 and then start
* CHALLENGE: Is there a different way to show the score? How about lighting up more LEDs for the more presses of the button?
* Share and play!
* How can we change the game to make it more interesting?
* Give option to look at code in “further” folder for 2 player version

## 5_coin_game.py

* Load the program “5_coin_game.py”
* Before testing it out - any ideas what this code does?
* Flash micro:bit
* Play the game
* Can you change any part of the game? Do you know what each line is doing?
* Make the movement faster each time you collect a coin
* CHALLENGE: modify so that we keep track of the score. Change some part of the game based on the score, or let the player win after reaching a certain total. HINT: you can look at the code in the “further” folder
* Introduce running_time() to check how long the micro:bit has been running
* How could we add a second coin? Need to do the following: * - add new variables (x2, y2) with random location * - add new code for detecting if the player reaches the coin * - update draw code to add a point at x2, y2
* Show participants how to change the game “mode” by adding another while loop
* Modify the game - can you make the game harder? Can you keep track of the score?