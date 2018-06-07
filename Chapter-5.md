# Signals vs Variables
1. _**Variables**_ can only be used inside processes, _**Signals**_ can be used inside or outside processes.
2. Any _**Variable**_ that is created in one process cannot be used in another process, _**Signals**_ can be used in multiple processes though they can only be assigned in a single process.
3. _**Variables**_ need to be defined after the keyword process but before the keyword begin. _**Signals**_ are defined in the architecture before the begin statement.
```vhdl
VAR_CASE : process (i_clk)
  variable Height: integer := 8;
begin
end process;
```
```vhdl
architecture COND of TRI_STATE is
  signal TRI_BIT: std_logic;
begin
end COND;
```
4. _**Variables**_ are assigned using the `:=` assignment symbol. _**Signals**_ are assigned using the `<=` assignment symbol.

5. _**Variables**_ that are assigned immediately take the value of the assignment. _**Signals**_ depend on if it's combinational or sequential code to know when the signal takes the value of the assignment.