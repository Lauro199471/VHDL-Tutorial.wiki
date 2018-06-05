# Register Transfer Level Combinational Circuits aka RTL
## IEEE numeric-std package
The IEEE numeric-std package adds two new data
types, unsigned and signed, and defines the relational and arithmetic operators over the
new data types.
```vhdl
library ieee;
   use ieee.std-logic-1164.all;
   use ieee.numric-std.all;  -- invoke numeric-std package
```
## Modeling with a Process
### Process
VHDL contains a number of sequential statements, which are executed in sequence. Since their behavior is different from that of a normal concurrent circuit model, these statements are encapsulated inside a **process**.
In verilog the process statement is equivalent to the `always@` block
```vhdl
process(sensitivity-list)
begin
   sequential statement;
   sequential statement;
   . . .
end process;
```
The sensitivity-list is a list of signals to which the process responds

### Sequential signal assignment statement
The simplest sequential statement is a sequential signal assignment statement. The simplified syntax is
``` vhdl
   sig <= value-expression;
```
**The statement must be encapsulated inside a process.**
When a signal is assigned multiple times inside a process, only
the last assignment takes effect
#### Example 
``` vhdl
process(a,b)
   begin
      c < = a and b;
      c <= a or b;
   end process;
```
is the same as
``` vhdl
process(a,b)
   begin
      c <= a or b;
   end process;
```
## If and Case Statements
If and case statements are two other commonly used sequential statements.
### If Statement
``` vhdl
if boolean-expr-1 then
   sequential-statements;
elsif boolean-expr-2 then
   sequential-statements;
elsif boolean-expr-3 then
   sequential-statements;
. . .
else
   sequential-statements;
end if;
```
```vhdl
process(a,b,c,m,n)
begin
   if m = n then
      r <= a + b + c ;
   elsif m > 0 then
      r <= a - b ;
   else
      r <= c + 1 ;
   end if;
end;
```
#### Priority encoder using an if statement 
``` vhdl
architecture if_arch of prio_encoder
begin
  process(r)
  begin
     if ( r ( 4 ) = ' 1 ' ) then
        pcode <= " 100 " ;
     elsif (r(3)='l')then
        pcode <= " 011 ";
     elsif (r(2)='l')then
        pcode <= " 010 " ;
     elsif (r(l)='l' ) then
        pcode <= " 001 " ;
     else
        pcode <= " 000 " ;
     end if;
  end process;
end if-arch;
```
### Case Statement
``` vhdl
case sel is
   when choice_1 =>
      sequential statements;
   when choice_2 =>
      sequential statements;
   .  .  .
   when others =>
      sequential statements;
end statements;
```
A case statement uses the **sel** signal to select a set of sequential statements for execution.
```vhdl
process(a,b,c,sel)
begin
   case sel is
      when "00" =>
          r <= a + b + c;
      when "10" =>
          r <= a - b;
      when others =>
          r <= c + 1;
      end case;
end;
```