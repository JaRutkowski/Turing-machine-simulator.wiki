# What is the Turing Machine?
A Turing machine is a hypothetical machine thought of by the mathematician Alan Turing in 1936. Despite its simplicity, the machine can simulate any computer algorithm, no matter how complicated it is. 

# Machine construction
It consists of an infinitely-long tape which acts like the memory in a typical computer, or any other form of data storage. The squares on the tape are usually blank at the start and can be written with symbols. At any one time, the machine has a head which is positioned over one of the squares on the tape. With this head, the machine can perform three very basic operations:

1. Read the symbol on the square under the head.
2. Edit the symbol by writing a new symbol or erasing it.
3. Move the tape left of right by one square so that the machine can read and edit the symbol on a neighbouring square.

The set of instructions makes simple program and can be explained as follows:
Colons can be used to align columns.

| Symbol read   | Write instruction | Move instruction |
| ------------- |:-------------:| ----------------------:|
| Blank         | None          | None                   |
| 0             | Write 1       | Move type to the right |
| 1             | Write 0       | Move type to the left  |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3

*  : ; ; 
* **Write instruction** : None; Write 1; Write 0
* **Move instruction** : None; Move tape to the right; Move tape to the right

To complete the program, the state changes during the execution of the program on the machine must be considered. The following changes must be aded to table which can now be called a state table:

* **Symbol read** : Blank; 0; 1
* **Write instruction** : None; Write 1; Write 0
* **Move instruction** : None; Move tape to the right; Move tape to the right
* **Next state** : Stop state; State 0; State 1

# Mathematical model

In mathematical model Turing Machine is described by the equation:

M = <Q, Σ, Γ, δ, q0, B, F>

The elements means:
Q - is a finite, non - empty set of states,

Σ - is the set of input symbols, that is, the set of symbols allowed to appear in the initial tape contents,

Γ - is a finite, non - empty set  of tape alphabet symbols;

δ - (Q \ F) x Γ → Q x Γ x {L,R} is a partial function called the transition function, where L is left shift, R is right shift. If δ  is not defined on the current state and the current tape symbol, then the machine halts

  	                

