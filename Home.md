Welcome to the Frogger wiki!
# Project Description
The project I chose to create is a re-make of the 1980's game Frogger. This game consists of a player-controller frog moving across several lanes with moving cars going from the left side of the screen to the right. The goal of this game is to get the frog across the roads all the way to the pond. The player controls the frog by moving it up, down, left, and right using keys on a DE1-SoC board. Once completed a winning screen will appear, waiting for the game to be reset. If the player comes in contact with any of the vehicles a losing screen will appear, implying you have lost the game.
# Design Description
The design of my Frogger game mainly consisted under one Verilog file where I drew the game and created multiple always blocks to controls the different functions of the game. Some of those functions include moving the cars across the screen, "winning" and "losing" logic, and player movement logic. These blocks have provided comments above them to help explain what each of them are used for. 
##_ vga_driver_to_frame_buf.v_
The Verilog file is the top-level module that includes almost all the code and logic for our game. 

