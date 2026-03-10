TEN CHIP-TEASING GAMES FOR THE LYNX
(c) Reading Lynx User Group 1985

Transcribed from the original booklet. All programs run on the 48k and 96k Lynx
unless otherwise stated. Othello and Hangman require the 96k Lynx.

FILES
-----
01_brickout.bas       - Brickout (Breakout clone) by Colin I Clayman
02_tennis.bas         - Tennis (2-player) by Colin I Clayman
03_squash.bas         - Squash (1-player) by Colin I Clayman
04_mastermind.bas     - Mastermind (logic game) by Colin I Clayman
05_snakebite.bas      - Snake Bite by Colin I Clayman
06_disassembler.bas   - Z80 Disassembler by Colin I Clayman
07_muncher_crunch.bas - Muncher Crunch (Pac-Man style) by S J Sawyer
08_lynx_logo.bas      - Lynx Logo (turtle graphics) by S J Sawyer
09_othello.bas        - Othello (96k only) by S J Sawyer & MR Sawyer
10_hangman.bas        - Hangman (96k only) by MR Sawyer

NOTES ON TRANSCRIPTION
----------------------
- Line numbers have been preserved where present in the original.
- The original booklet warns: 1 = number one, l = little el, I = large letter I.
  Care has been taken to distinguish these throughout.
- The Disassembler (06) uses line numbers in the 100000+ range as it is designed
  to be appended to other programs. To disassemble the Lynx ROM, prepend:
    10 REM ROM DISASSEMBLY
    20 PROC DISAS(0,&3FFF)
    30 END
- Some OCR ambiguities exist in the original scan; lines that were unclear
  have been transcribed as faithfully as possible from context.
- The DATA statements in 06_disassembler.bas at lines 101160-101170 contain
  the word "space" where a literal space character was printed in the original
  (used as padding in string arrays). These should be replaced with actual
  space characters when entering the program.
- The 9400 DATA block in Hangman (10) was not fully legible in the scan;
  placeholder values have been substituted.
