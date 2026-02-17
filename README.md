# Lab 05 - Combinatorial Logic

In this lab, you’ve learned real world applications of digital logic, as well
as how to assemble your own Verilog modules. In addition, you’ve learned how
the constraints file maps your inputs and outputs to real pins on the FPGA.

## Rubric

|Item|Description|Value|
|-|-|-|
|Summary Answers|Your writings about what you learned in this lab.|25%|
|Question 1|Your answers to the question|25%|
|Question 2|Your answers to the question|25%|
|Question 3|Your answers to the question|25%|

## Name: Teresa Vu (Group 14), Christian Trevino (Group 5)

## Lab Summary:

In this lab we built two combinational logic circuits in Verilog and tested them in simulation. Then we used a top module and constraints file to connect the circuits to the Basys3 board switches and LEDs so the outputs matched the truth tables.

## Lab Questions

### 1 - Explain the role of the Top Level file.

The top file connects everything together. It links the circuit modules to the board inputs and outputs so the FPGA knows what signals go to switches and LEDs.

### 2 - Explain the function of the Constraints file.

The constraints file maps signals to the physical FPGA pins. It tells Vivado which pins are switches, LEDs, etc., so the hardware works correctly.

### 3 - Was the selection of Minterm and Maxterm correct for each circuit? What would you have chosen? 

Yes, they were correct because they matched the truth tables. I would also use minterms since they make it easier to write the logic and simplify it.

