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
## Combinational Always Block in Verilog:
```verilog
always @ (input_1 or input_2)
  begin
    and_gate = input_1 & input_2;
end
```