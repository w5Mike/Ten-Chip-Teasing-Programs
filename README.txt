TEN CHIP-TEASING GAMES FOR THE LYNX
(c) Reading Lynx User Group 1985

Transcribed from the original booklet (using AI). All programs run on the 48k 
and 96k Lynx unless otherwise stated. Othello and Hangman require the 96k Lynx.

*** THESE FILES MAY CONTAIN BUGS AND TRANSCRIPTION ERRORS. ***

FILES AND DESCRIPTIONS
----------------------

01_brickout.bas  -  Brickout by Colin I Clayman (1985)

  This program plays the game of Brickout (or Breakout). Your aim is to knock
  out the most coloured bricks with 10 balls without the ball going out of play
  past your bat. The ball bounces on the walls of the court, and the bricks.
  The highest score to date is shown.

  Use the left and right arrow keys to control the bat. At the end of the game,
  you can press the 'Q' key to quit or any other key for another game.

02_tennis.bas  -  Tennis by Colin I Clayman (1985)

  This program allows two players to play a 3-set tennis match with normal
  scoring.

  The player on the left (1) uses the up and down arrows to control his bat.
  The player on the right (2) uses the left and right arrow keys to control his
  bat.

  At the end of a match, you can press the 'N' key to quit, or the 'Y' key for
  another match.

03_squash.bas  -  Squash by Colin I Clayman (1985)

  This program plays a squash game for 1 player. It is similar to the 2-player
  tennis game.

  Your aim is to get the most hits in the 21 balls without the ball going out
  of play past your bat. The ball bounces on the 3 walls of the court. The
  highest score to date is shown.

  The player uses the up and down arrows to control his bat.

  At the end of a match, you can press the 'N' key to quit, or the 'Y' key for
  another game.

04_mastermind.bas  -  Mastermind by Colin I Clayman (1985)

  This is a logic guessing game in which the computer thinks of a number and
  you have to guess it by giving it numbers of the same length. For each guess
  you are told:
    - how many digits tally in their right place: given by WHITE pegs
    - how many other digits tally, but in the wrong place: given by BLACK pegs

  If you give a number of the wrong length, you are asked if you want to give
  up. If you do, the number is revealed and the game ends.

  To start the game you are asked how many digits you want, between 1 and 9.
  5 digits is often a good game to play.

05_snakebite.bas  -  Snake Bite by Colin I Clayman (1985)

  Guide the snake, using the arrow keys, to eat the green Frogs. When you do,
  a poisonous Blue Frog appears, or, more rarely, a Magic Mushroom. You may eat
  the Mushroom before it disappears again and you may also eat a Blue Frog but
  only immediately after eating a Mushroom.

  You must not crash into yourself or a red wall, or a Blue Frog when you have
  not just eaten a Mushroom; otherwise the Snake dies and the game is over.

  When you have eaten all the Green Frogs and remaining Mushrooms the game
  restarts with first one pair of interior walls and next with two pairs. If
  you get through that the game restarts at a faster speed, until the highest
  speed level 9.

  The program keeps track of the highest score in all games played in one run.

  To play just answer: "What skill level (0:9)?" at the start. RETURN on its
  own means 0, the lowest speed.

06_disassembler.bas  -  Z80 Disassembler by Colin I Clayman (1985)

  This BASIC procedure will disassemble machine code programs into standard Z80
  op-code mnemonics with hexadecimal operands.

  Any unrecognised instruction will be output as hexadecimal.

  The listing is printed to the screen, but by changing the PRINTs into LPRINTs
  it can be sent to a printer. The listing may be stopped, and restarted, at
  any time by pressing any key.

  This has been written as a procedure so that it may be appended to any
  program and called to disassemble any addresses. For example, to disassemble
  the LYNX ROM, use it with:
    10 REM ROM DISASSEMBLY
    20 PROC DISAS(0,&3FFF)
    30 END

  The procedure works basically by looking at the various bits of the op-code
  byte and testing these in IF statements to construct the mnemonics.
  Accordingly, although written entirely in BASIC, it is quite efficient as it
  makes use of the patterns inherent in the Z80 instruction set.

  NOTE: 1) For the £ sign type a hash sign (#)
        2) Be careful to type the right number of spaces in strings, otherwise
           the instructions will be garbage.

07_muncher_crunch.bas  -  Muncher Crunch by S J Sawyer (1985)

  You are a man in the middle of a maze. You have got to eat as many 'crunches'
  as possible before the monster catches you, using the arrow keys to move. The
  problem is that you cannot go back where the 'crunches' have been eaten.

08_lynx_logo.bas  -  Lynx Logo by S J Sawyer (1985)

  Lynx Logo is a simple graphics program. It is simplicity itself to draw any
  shape you require using easy to use instructions.

  NOTE: ALWAYS PUT A SPACE BETWEEN COMMAND AND NAME OR NUMBER.

  Commands:
    LI        List a Procedure
    DLIST     List of Procedures
    CL        Clears Screen and Sets to Start Position
    SA        Save Program
    FD n      Draws a Line Forwards (n = Distance to Move)
    BW n      Draws a Line Backwards (n = Distance to Move)
    RT n      Turns Right (n = number of Degrees)
    LT n      Turns Left
    RESET     Run Program i.e. Clear Everything
    RP        Repeat Action (note: DO NOT REPEAT WITHIN A REPEAT)
    DF nnnn   Define Procedure - must be a name of Four Characters
    EN        End a Procedure
    UN n      Until n - Finish a Repeat (n = number of times repeated)
    INK n     Change Ink Colour to n

  To define a procedure called Fred (procedure names must be 4 characters):
    First type DF FRED  (the cursor will go green), then type instructions,
    and end with EN. To run the procedure, enter the name Fred.

  Example - how to draw a square:
    DF SQUR   (define procedure)
    RP        (repeat)
    FD 50     (Forward 50)
    RT 90     (Right Turn 90 degrees)
    UN 4      (Until 4 times)
    EN        (End procedure)

09_othello.bas  -  Othello by S J Sawyer and MR Sawyer (1985)
                   [Requires the 96k Lynx]

  The object of the game is to finish the game with as many of your pieces as
  possible on the board. Every move you make must lead to your opponent's pieces
  being changed to your pieces.

10_hangman.bas  -  Hangman by MR Sawyer (1985)
                   [Requires the 96k Lynx]

  This version of Hangman is for one or two players. The object of the game is
  to guess the word as quickly as possible. If you are too slow or your opponent
  beats you, you will be hanged. Both players have the same length of word.


NOTES ON TRANSCRIPTION
----------------------
- Line numbers have been preserved where present in the original.
- The original booklet warns: 1 = number one, l = little el, I = large letter I.
  Care has been taken to distinguish these throughout.
- The Disassembler (06) uses line numbers in the 100000+ range as it is designed
  to be appended to other programs.
- Some OCR ambiguities exist in the original scan; lines that were unclear
  have been transcribed as faithfully as possible from context.
- The DATA statements in 06_disassembler.bas at lines 101160-101170 contain
  the word "space" where a literal space character was printed in the original
  (used as padding in string arrays). These should be replaced with actual
  space characters when entering the program.
- The 9400 DATA block in Hangman (10) was not fully legible in the scan;
  placeholder values have been substituted.
