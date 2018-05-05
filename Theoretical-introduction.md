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

To complete the program, the state changes during the execution of the program on the machine must be considered. The following changes must be aded to table which can now be called a state table:

| State   | Symbol read   | Write instruction | Move instruction | Next state |
| ------------- | ------------- |:-------------:| ----------------------:| ------------- |
| `State 0`     | Blank         | None          | None                   | `Stop state`  |
|               | 0             | Write 1       | Move type to the right | `State 0`     |
|               | 1             | Write 0       | Move type to the left  | `State 1`     |

# Mathematical model

In mathematical model Turing Machine is described by the equation:

**M = <Q, Σ, Γ, δ, q0, B, F>**

The elements means:

_Q_ - is a finite, non - empty set of states,

_Σ_ - is the set of input symbols, that is, the set of symbols allowed to appear in the initial tape contents,

_Γ_ - is a finite, non - empty set  of tape alphabet symbols;

_δ_ - (Q \ F) x Γ → Q x Γ x {L,R} is a partial function called the transition function, where L is left shift, R is right shift. If δ  is not defined on the current state and the current tape symbol, then the machine halts.

Below is the simply example of mathematical model of the exemplary Turing Machine:

_Q_ - {A, B, C, ∅} (states),

_b_ - ∅ (blank symbol),

_Σ_ - {1} (input symbol),

_Γ_ - {0, 1} (tape alphabet symbols);

_q0_ - A (initail state),

_F_ - ∅ (final state),

_δ_ - state table ilustrated below (transition function).

Initailly all cells in the tape are marked with blank symbol.

| State   | Symbol read   | Write instruction | Move instruction | Next state |
| ------------- | ------------- |:-------------:| ----------------------:| ------------- |
| `State A`     | 0             | Write 1       | Move type to the right | `State B`     |
|               | 1             | Write 1       | Move type to the left  | `State C`     |
| `State B`     | 0             | Write 1       | Move type to the left  | `State A`     |
|               | 1             | Write 1       | Move type to the right | `State B`     |
| `State C`     | 0             | Write 1       | Move type to the left  | `State B`     |
|               | 1             | Write 1       | Move type to the right | `Stop state`  |

In another representation the table can be as follow:

| Type symbol   | `Current state A` | `Current state B` | `Current state C` |
| ------------- | :-----------: |:-------------:| :---------------------:|
| ------------- | **W M N**     | **W M N**     | **W M N**              |
| 0             | 1 R `B`       | 1 L `A`       | 1 L `B`                |
| 1             | 1 L `C`       | 1 R `B`       | 1 R `Stop state`       |


  	                

