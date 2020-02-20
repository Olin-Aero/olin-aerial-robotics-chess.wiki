# How to run the bebop:
1. Turn on the computer and get it running.
2. Plug the router into the wall and turn it on. (Unknown if needed)
3. Plug an ethernet cord into the internet port of router and the wall outlet. (Unknown if needed)
4. Plug another ethernet cord into the computer and the ethernet of the router. (Unknown if needed)
5. Get the flight controller of the bebop you want to use (looks like a radio thingy controller) and turn it on. If it starts beeping incessantly, just try to return all switches and dials to normal. If the battery is low it will tell you in the display.
6. Flick the switch in the back right to on.
6. Turn the bebop on by pressing the power button briefly. The power button will flash once, turn solid, beep four times, flash for some time, then finally turn solid. 
7. Press the power button three times in a row to connect it. You'll here one beep, then two beeps. If it does that, it is connected.
8. Back to the computer, connect the computer to the wireless connection that has Bebop.
9. Then run the following commands in order: 
```
roscore
```
```
roslaunch iarc_main manual_single_drone.launch n:=<number of the drone you want>
```

1: Alexa 2: Google 3: Siri 4: Clippy
```
rosrun iarc_main bebop_keyboard_multi.py
```

