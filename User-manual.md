**User manual:**

The app offers standard chess game model. All standard moves are possible. The game result is constantly calculated. That means you can move in order to preserve standard chess rules. White always starts. If you choose Human vs Computer mode, Human is always white.

The game starts with classic Human vs Human layout. On the right, there is a side menu which holds all the options you might need. The buttons with a bit of descripiton are listed below.




**Human vs Human:**

Starts new game (resets the board, timer and result) in Human vs Human format.

**Human vs Computer:**

Starts new game (resets the board, timer and result) in Human vs AI format. AI makes move immediately after the human player does.


**Custom Game:**

Starts new custom game. This button can be clicked only if custom board was previously created. If not so, there will appear a warning "unplayable" in console section. Custom game cannot simulate castling or en pessant properly since there is no data about previous moves.

**Create Custom Board:**

Initializes new plain board. By clicking on each spot the menu with pieces will pop up and will let you choose which piece to place. 


**Save Game:**

Saves the current game.

**MULTIPLAYER** section:

Has two buttons:
* **white**
* **black**

black/white is just a way to distinguish sender and reciever on the first turn. White starts and then they swap regularly. Both player has to agree on who will start. **black** must be clicked before the sender (**white**) sends the first move. Clocks start when **white** is cliked.

**Load Game:**

Loads saved game. If load fails you wil be notified in console.

**Time window:**

Shows current chess clock time progress. Before the game starts, you can specify the time by clicking into the window and write your own. Input MUST be integer bigger than 0. Otherwise you will be notified in console.
This window cannot be modified during the game, only before it's start.

**Set time:**

Starts the time.

**CONSOLE:**

Works as notificator and error reporter for you if you do something incorrectly.


**MOVE:**

Move can be created by 2-phase click. Game itself will warn you if your move is invalid (with color notification).
* clicking on piece
* clicking on final destination

 **AI PROPERTIES:**
1.   will never run out of time (technically it can but it 99,99% of time wont)
2.  in promotion will always choose queen
3.  plays random moves but still according to the rules (prevents check)

**GAME END:**

When the game happens to result in checkmate/stalemate the result will appear on the screen. It won't accept any new moves and you will have to start new game.

**TIME:**

When one of the players runs out of time he lose. Time does not have to be set, it is purely optional feature. In networking game the time **IS** mandatory.