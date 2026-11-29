README.md TURING MACHINE 

Tape Turing Machine Simulator

**Language & Version:** Java (JDK 27; Compatible with JDK 11+)
**Offline Dependencies:** None

## How to Setup & Run Commands
1. Unzip the .zip file and open a terminal inside the project directory
2. Verify the `java` and `.txt` files are in the folder
3. Compile all Java files: ` javac *.java `
4. java Main to run the simulator  

## Controls
step — Execute one step/instruction at a time.
run — Execute all remaining instructions until HALT, ERROR, or LIMIT REACHED
reset — Reset the tape, head position, and step count back to the initial state
quit — Exit the simulator

## Program Files & Input Tape Formats
* **Program Files (.txt)** — Plain text files containing one instruction per line using uppercase commands
    * `LEFT` — Move tape head one cell left
    * `RIGHT` — Move tape head one cell right
    * `WRITE <symbol>` — Write a single non-whitespace character (use _ for blank)
    * `GOTO <label>` — Jump unconditionally to <label>
    * `IF <symbol> GOTO <label>` — Jump to `<label>` if the current cell matches `<symbol>` (case-sensitive)
    * `HALT` — Stop execution normally
    * Labels are defined as ` LABEL: ` before an instruction, and ` # ` starts a comment
* **Input tape:** Entered as a single string of non-whitespace characters (or left empty for an all-blank tape)

## Known Limitations
* The tape is bounded on the left at index `0`; executing `LEFT` at index `0` stops execution with `ERROR`
* Step limits must be an integer between `1` and `10000` (default `10000`)
* Initial input tapes cannot contain spaces or whitespace characters


## Design Explanation



## Test Log



## AI Usage Disclosure

Used AI in assisting of debugging code, and explaining the test requirements.