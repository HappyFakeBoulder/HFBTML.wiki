### Welcome to the HFBTML wiki!

### The following is a basic documentation of HFBTML. It assumes that you followed the directions in README.md.
### It was copied and pasted, so it might not be perfectly suitable.

A program in HFBTML consists of a set of "program cards" for a Turing Machine.
Each program can have as many cards as the programmer desires, and they each
must have a newline, four hyphens, and another newline after it, except for
the last one. Each card is a set of lines - as many as there are used character
types on the Turing Machine - which each describe, when the machine is using
that card and a specific character is read on the tape, what exactly to do.
Each line is the character to check for (one line for each character), the
character to write at that position (which is sometimes the same as the scanned
character), the direction to move in (represented by R for right, L for left,
and S for stay), and the card number to switch to afterwards (starts counting
at zero, although often one uses card 0 as a halt card). There are no spaces
between each of these items in the line. Upon execution, the interpreter
prompts the user for input of what to put on the starting tape. The head of
the simulated Turing Machine starts at the far left character of the starting
tape, and 1024 spaces are added to each side of the inputted starting tape.
The Turing Machine is then simulated to run through the tape (starting with card
1 in this interpreter, but it can vary), reading each character, re-writing
in that spot according to the card, moving according to the card, and changing
the card according to the card. As there is no official halting system in this
version of the language, a subsitute could be made by, for each line in some card,
having xxSn, where x is a character used in the machine (you must include all
characters that are used in the machine) and n is the card number that this is
written on. If you have any more questions about the language, contact
HappyFakeBoulder.