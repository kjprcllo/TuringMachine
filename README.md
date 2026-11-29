## Turing Machine

**Language & Version:** Java (JDK 27; Compatible with JDK 11+)  
**Offline Dependencies:** None

## How to Setup & Run Commands
1. Unzip the .zip file and open a terminal inside the project directory  
2. Verify the `java` and `.txt` files are in the folder  
3. Compile all Java files: `javac *.java`  
4. Use `java Main` to run the simulator    

## Controls
step — Execute one step/instruction at a time.  
run — Execute all remaining instructions until HALT, ERROR, or LIMIT REACHED  
reset — Reset the tape, head position, and step count back to the initial state  
quit — Exit the simulator  

## Program Files & Input Tape Formats
* **Program Files (.txt)** — Plain text files containing one instruction per line using uppercase commands  
    * `LEFT` — Move tape head one cell left  
    * `RIGHT` — Move tape head one cell right  
    * `WRITE <symbol>` — Write a single non-whitespace character (use `_` for blank)  
    * `GOTO <label>` — Jump unconditionally to <label>  
    * `IF <symbol> GOTO <label>` — Jump to `<label>` if the current cell matches `<symbol>` (case-sensitive)  
    * `HALT` — Stop execution normally  
    * Labels are defined as `LABEL:` before an instruction, and `#` starts a comment  
* **Input tape:** Entered as a single string of non-whitespace characters (or left empty for an all-blank tape)  

## Known Limitations
* The tape begins at index `0`; executing `LEFT` at index `0` keeps the head at index `0` and counts as one step  
* Step limits must be an integer between `1` and `10000` (default `10000`)  
* Initial input tapes cannot contain spaces or whitespace characters  


## Design Explanation
I split the turing machine into five java classes so the parsing, state tracking, execution, and terminal display stay separate. Before anything runs, `ProgramParser` reads the `.txt` file in two passes: first it records all `LABEL:` definitions and checks for duplicates, then it validates the uppercase commands which are `LEFT`, `RIGHT`, `WRITE`, `GOTO`, `IF`, `HALT` and makes sure every `GOTO` target label actually exists, turning each valid line into an `Instruction` object.

During execution, `MachineState` tracks the tape using a `HashMap<Integer, Character>` (so any unvisited index automatically defaults to `_`), along with the head index starting at `0`, the program counter, the step count, and the current status (`READY`, `RUNNING`, `HALTED`, `LIMITED REACHED`, or `ERROR`), `ExecutionEngine` runs one instruction per `step` or loops during `run`, stopping with the `ERROR` if the head tries to move `LEFT` at index `0` or falls past the final instruction, `HALTED` when `HALT` runs (even on the exact final step limit), or `LIMIT REACHED` if the step limit is hit first. `Main` handles the terminal prompts, `reset`, and printing the tape view.

## Test Log
| # | Program / Case | Input Tape | Step Limit | Actual Result | Status |
|---|---|---|---|---|---|
| 1 | `sample_append.txt` | `101` | 10000 | `HALTED` in 12 steps, final tape `1011`, head at index 3 | PASS |
| 2 | `sample_append.txt` | *(empty)* | 10000 | `HALTED` in 3 steps, final tape `1`, head at index 0 | PASS |
| 3 | `sample_append.txt` | `101` | 12 | `HALTED` at 12 / 12 steps (halts cleanly on exact final step) | PASS |
| 4 | `test_flip.txt` | `101` | 10000 | `HALTED` in 15 steps, final tape `010`, head at index 2 | PASS |
| 5 | `test_loop.txt` | `10` | 5 | Stops with `LIMIT REACHED` at 5 / 5 steps | PASS |
| 6 | `test_left_bounds.txt` | `10` | 10000 | Stays at index 0 on `LEFT`, then `HALTED` in 2 steps (`head` at 0, tape `10`) | PASS |
| 7 | `test_fall_off.txt` | `10` | 10000 | Stops with `ERROR` when `pc` falls past the final instruction | PASS |
| 8 | `test_immediate_halt.txt` | `10` | 10000 | `HALTED` immediately after step 1, head stays at index 0 | PASS |
| 9 | `test_erase_and_case.txt` | `aA` | 10000 | `'a'` does not match `IF A` (case-sensitive); writes `_` without shifting `'A'`, then writes `#` -> `_#` | PASS |
| 10 | `step` vs. `run` & `reset` | `101` | 10000 | 12 `step` commands match `run` output; `reset` restores step 0 (`READY`) | PASS |
| 11 | `test_invalid_syntax.txt` | — | — | Rejected before running with Line 1 syntax error | PASS |
| 12 | `test_undefined_label.txt` | — | — | Rejected before running with undefined `GOTO` label error | PASS |
| 13 | `test_duplicate_label.txt` | — | — | Rejected before running with Line 2 duplicate label error | PASS |
| 14 | Invalid CLI inputs (`1 0`, `0`, `-5`, `abc`, `60000`) | `1 0` | `0`, `-5`, `abc`, `60000` | Rejects spaces in tape and out-of-range/non-numeric limits and re-prompts | PASS |

## AI Usage Disclosure
I used AI in assisting of debugging code, explaining the test requirements, double-check the edge cases (moving `LEFT` at index 0, exact step limits, and falling past the end of a program), and creating a roadmap and checklist for the project.

I wrote, compiled, and tested all Java code and `.txt` program files myself.
