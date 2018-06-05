#  Writing Combinational and Sequential Code
Processes (in VHDL) and Always Blocks (in Verilog) are fundamental and they need to be well understood. They behave in exactly the same way, so both are introduced here for you, if you are learning just one language right now, pay attention to the examples focused at that particular language. Processes or Always Blocks are used in two main scenarios:

    1. To define a block of COMBINATIONAL logic
    2. To define a block of SEQUENTIAL logic
## Combinational Logic
Combinational (or combinatorial) logic is logic that does not require a clock to operate
![comb4](https://user-images.githubusercontent.com/13907836/40991240-f65f6a2c-68a7-11e8-8d97-aa04476fcb18.gif)
## Sequential Logic
Sequential logic is logic that does require a clock to operate

![seq4](https://user-images.githubusercontent.com/13907836/40991260-104c6c6e-68a8-11e8-90f2-34e62720d7a4.gif)

## Combinational process in VHDL 
```vhdl
process (input_1, input_2)
begin
    and_gate <= input_1 and input_2;
end process;
```

or 

```vhdl
and_gate <= input_1 and input_2;
```
## Combinational Always Block in Verilog:
```verilog
always @ (input_1 or input_2)
  begin
    and_gate = input_1 & input_2;
end
```

or

```verilog
assign and_gate = input_1 & input_2;
```

In the both the VHDL and Verilog code above, **input_1** and **input_2** are in what is called a **sensitivity list**. The sensitivity list is a list of all of the signals that will cause the Process/Always Block to execute. In the example above, a change on either input_1 or input_2 will cause the Process/Always Block to execute. This process/always block takes the two inputs, perform an "and" operation on them, and stores the result in the signal and_gate.

## Sequential process in VHDL 
```vhdl
process (i_clock)
begin
  if rising_edge(i_clock) then
    and_gate <= input_1 and input_2;
  end if;
end process;
```
## Sequential Always Block in Verilog:
```verilog
always @ (posedge i_clock)
  begin
    and_gate <= input_1 & input_2;
  end
```
The value of and_gate will only be updated on the clock edges! In this case we used the keyword **rising_edge** for the VHDL example or the equivalent posedge for the Verilog Example which means when the clock goes from a 0 to a 1.
_**Sequential logic is what the majority of your FPGA design will be constructed with**_