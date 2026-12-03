# BOOLEAN_FUNCTION_MINIMIZATION

**AIM:**

To implement the given logic function verify its operation in Quartus using Verilog programming.

F1= A’B’C’D’+AC’D’+B’CD’+A’BCD+BC’D 

F2=xy’z+x’y’z+w’xy+wx’y+wxy

**Equipment Required:**

Hardware – PCs, Cyclone II , USB flasher

**Software – Quartus prime**

**Theory**

**Logic Diagram**

**Procedure**

1.	Type the program in Quartus software.

2.	Compile and run the program.

3.	Generate the RTL schematic and save the logic diagram.

4.	Create nodes for inputs and outputs to generate the timing diagram.

5.	For different input combinations generate the timing diagram.


**Program:**

* Program to implement the given logic function and to verify its operations in quartus using Verilog programming. 

Developed by: RegisterNumber:*26007980
```
module Boolean_min (
    input  A, B, C, D,
    input  w, x, y, z,
    output F1,
    output F2
);

    // F1 = A'B'C'D' + AC'D' + B'CD' + A'BCD + BC'D
    assign F1 = (~A & ~B & ~C & ~D) | 
                ( A & ~C & ~D) | 
                (~B &  C & ~D) | 
                (~A &  B &  C &  D) | 
                ( B & ~C &  D);

    // F2 = xy'z + x'y'z + w'xy + wx'y + wxy
    assign F2 = ( x & ~y &  z) | 
                (~x & ~y &  z) | 
                (~w &  x &  y) | 
                ( w & ~x &  y) | 
                ( w &  x &  y);

endmodule
```


**RTL realization**
```
### Gate-Level Logic Summary
* **For $F_1$:** Implemented using 5 multi-input AND gates (for the minterm product terms `A'B'C'D'`, `AC'D'`, `B'CD'`, `A'BCD`, and `BC'D`), 4 NOT gates (inverters for `A`, `B`, `C`, `D`), and 1 five-input OR gate combining the outputs.
* **For $F_2$:** Implemented using 5 three-input AND gates (for the product terms `xy'z`, `x'y'z`, `w'xy`, `wx'y`, and `wxy`), 4 NOT gates (inverters for `w`, `x`, `y`, `z`), and 1 five-input OR gate combining the outputs.

*(Paste Quartus RTL Viewer screenshot here)*
```


**Output:**
```

### Truth Table for F1 ($A'B'C'D' + AC'D' + B'CD' + A'BCD + BC'D$)

| A | B | C | D | F1 |
|---|---|---|---|----|
| 0 | 0 | 0 | 0 | 1  |
| 0 | 0 | 0 | 1 | 0  |
| 0 | 0 | 1 | 0 | 1  |
| 0 | 0 | 1 | 1 | 0  |
| 0 | 1 | 0 | 0 | 0  |
| 0 | 1 | 0 | 1 | 1  |
| 0 | 1 | 1 | 0 | 0  |
| 0 | 1 | 1 | 1 | 1  |
| 1 | 0 | 0 | 0 | 1  |
| 1 | 0 | 0 | 1 | 0  |
| 1 | 0 | 1 | 0 | 1  |
| 1 | 0 | 1 | 1 | 0  |
| 1 | 1 | 0 | 0 | 1  |
| 1 | 1 | 0 | 1 | 1  |
| 1 | 1 | 1 | 0 | 0  |
| 1 | 1 | 1 | 1 | 0  |

### Truth Table for F2 ($xy'z + x'y'z + w'xy + wx'y + wxy$)

| w | x | y | z | F2 |
|---|---|---|---|----|
| 0 | 0 | 0 | 0 | 0  |
| 0 | 0 | 0 | 1 | 1  |
| 0 | 0 | 1 | 0 | 0  |
| 0 | 0 | 1 | 1 | 1  |
| 0 | 1 | 0 | 0 | 0  |
| 0 | 1 | 0 | 1 | 1  |
| 0 | 1 | 1 | 0 | 1  |
| 0 | 1 | 1 | 1 | 1  |
| 1 | 0 | 0 | 0 | 0  |
| 1 | 0 | 0 | 1 | 1  |
| 1 | 0 | 1 | 0 | 1  |
| 1 | 0 | 1 | 1 | 1  |
| 1 | 1 | 0 | 0 | 0  |
| 1 | 1 | 0 | 1 | 1  |
| 1 | 1 | 1 | 0 | 1  |
| 1 | 1 | 1 | 1 | 1  |
```

**RTL**


**Timing Diagram**

**Result:**

Thus the given logic functions are implemented using and their operations are verified using Verilog programming.

