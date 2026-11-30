# CS371-Atari-Pong-Project
Contact Info
============

Group Members & Email Addresses:

- Brooke Jackson, bija222@uky.edu
- Myra Jones, majo286@uky.edu

Versioning
==========

Github Link: https://github.com/BrookeJackI/CS371-Atari-Pong-Project

General Info
============
This file describes how to install/run this program and anything else the user should know.

Install Instructions
====================
- (Player A & B) Install Python onto your computer

- (Player A & B) Open Virtual Studio Code.
  Player A will open both the pongServer.py and pongClient.py.
  Player B will only open pongClient.py.

- Run the following line to install the required libraries for this project:
    `pip3 install -r requirements.txt`
  
- (Player A) Open a terminal, 'cd pong', 'py pongServer.py 5000' to run the Server

- (Player B) Open a terminal, 'py pongClient.py', a window will pop up with the pong image and 3 input

- (Player A) Open a new terminal, 'py pongClient.py', an identical window will pop up with the pong image and 3 input

- (Player A & B) Input Player A's computer IPv4, port 5000, and each player's respective initials

- (Player A & B) Click join and play to 5.

- After round 1 is over, choose to play again by clicking the space bar, or simply stop playing

- To open the leaderboard:
    1) Player running pongServer runs "py pongServer.py 5000".
    2) Terminal will say "Leaderboard page available on port 80".
    3) Go to Chrome, paste "http://localhost", and the Pong Leaderboard will appear. 

Other Notes
===========
- Both computers must be on the same wifi or vpn network

- To play a new game after one has finished, you must restart the server and connect the clients again.

- to restart the server:
      1) Disconnect both client winows by closing the game windows on each computer
      2) Close the server by navigating to the server window and pressing "ctrl+c"
      3) In the same server window enter "python pongServer.py" to restart the server
      4) Go into both client windows and enter "python pongClient.py" 
      5) Simply click join on the client game window on the computer in which the server is running on
      6) In the client window that is not running the server, you must enter in the IP address of the computer that is running the Server again, once the correct IP is entered into the "Server IP" field, click join
