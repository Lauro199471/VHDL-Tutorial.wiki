![vhdl_logo](https://user-images.githubusercontent.com/13907836/40757552-f59bc41e-643d-11e8-8050-4c7901d4c3bb.jpg)

**VHDL models** consist of two major parts: 
1) Entity Declaration - defines the I/O of the model 
2) Architectural body – describes the operation of the model 

# What is the Entity
Entity is the description of the interface between a design and its external environment.
 ![2](https://user-images.githubusercontent.com/13907836/40758204-0bac829a-6441-11e8-9df4-c8ad028b2f27.png)     

In this case, the Entity is **Switch 0(input), Switch 1(input), LED 0(output) , LED 1(output)**. Also, the Entity is what type of ports they will be ( input , output , inout , etc )
## Format of Entity Declaration: 
```vhdl
entity entity_name is
 port(signal_name(s): mode signal_type;
      :
      signal_name(s): mode signal_type);
end entity entity_name; 
```
## Example Code Circuit Above
```vhdl
entity Switches_LEDs is
 port( switch_0 : in  STD_Logic;
       switch_1 : in  STD_Logic;
       LED_0    : out STD_Logic;
       LED_1    : out STD_Logic);
end Switches_LEDs; 
```

# What is the Architecture
An architecture is a description of the inner design operation and it must be assigned to an entity. **The architecture can be assigned to one entity only but one entity may be assigned to a number of architectures.** The architecture basically describes how/what is the circuit going to behave. 

![4](https://user-images.githubusercontent.com/13907836/40759986-73af6b48-6449-11e8-85cc-07f391eef3f4.png)

![3](https://user-images.githubusercontent.com/13907836/40758495-775b9534-6442-11e8-847d-84f12fd0fbfb.png)

In this case, the Architecture is **Circuit X**
## Format of Architecture Body: 
```vhdl
architecture architecture_name of entity_name is
begin
 :
end architecture architecture_name; 
```
## Example Code Circuit Above
```vhdl
architecture Switches_Architecture of Switches_LEDs is
begin
   LED_0 <= switch_0;
   LED_1 <= switch_1;
end Switches_Architecture; 
```

# Data type and operators
## std-logic type
The std-logic type is defined in the **std-logic-1164** package and consists of nine values

Three of the values,’0’,’1’ and ’Z’ , which stand for logical 0,logical 1, and high impedance, can be synthesized

Two values, ’U’ and ’X’ , which stand for “uninitialized” and “unknown” (e.g., when signals with ’ 0’ and ’1’ values are tied together), may be encountered in simulation.

The other four values, ’-’ , ’H’ , ’L’ , and ’W’, are not used in the book I am reading.

## Vectors
A signal in a digital circuit frequently contains multiple bits. The std-logic-vector data type, which is defined as an array with elements of std-logic, can be used for this purpose. For example, let a be an 8-bit input port. It can be declared as
```vhdl
a : in std-logic-vector ( 7 downto 0 );
```

# Logical operators
Several logical operators, including not, and, or, and xor, are defined over the **std-logic-vector** and **std-logic** data type

## Signal
(in verilog they are called Wires)The architecture body may include an optional declaration section, which specifies constants, internal signals, and so on. All signals that are used by the architecture must be defined between the “is” and the “begin” keywords.
```vhdl
architecture architecture_name of entity_name is
    signal pO, pl : std-logic;
begin
  --sum of two product terms
  eq <= pO or pl;
  
   -- product terms
   pO <= ( not i0 ) and ( not il );
   pl <= i0 and il;
end architecture_name;
```
Two internal signals are declared in this program:
```vhdl
 signal pO , pl : std-logic;
```
The main description, encompassed between **begin** and **end**, contains three concurrent statements. Unlike a program in C language, in which the statements are executed sequentially, concurrent statements are like circuit parts that operate in parallel. The signal on the left-hand side of a statement can be considered as the output of that part, and the expression specifies the circuit function and corresponding input signals. For example, consider the statement.
```vhdl
 eq <= pO or pl;
```
# STRUCTURAL DESCRIPTION
VHDL provides a mechanism, known as component instantiation, to perform this task. This type of code is called
structural description.
![untitled diagram](https://user-images.githubusercontent.com/13907836/40824931-ce4306dc-652a-11e8-8867-ee01fc3d5f0c.png)

That is the structure how a library and making your own library's and packages.

### Example
simple circuit 

![2](https://user-images.githubusercontent.com/13907836/40811023-85779fee-64e4-11e8-853b-734efd8871d0.png)

#### And_gate.vhd
```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity and_gate is
  port (
   -- Inputs
   in1 : in  std_logic;
   in2 : in  std_logic;
   -- Outputs
   out1 : out std_logic
  );
end and_gate;

architecture Circuit of and_gate is
begin
   out1 <= in1 and in2;
end Circuit;
```

#### My_Package.vhd
```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

package my_package is
   component and_gate
      port (
         in1 : in  std_logic;
         in2 : in  std_logic;
         out1 : out std_logic
      );
   end component;
end package my_package;
```

#### top_and_gate.vhd
```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

library my_library;
use my_library.my_package.all;

entity top_and_gates is
    Port ( A : in  STD_LOGIC;
           C : in  STD_LOGIC;
           B : in  STD_LOGIC;
           O : out STD_LOGIC;
end top_and_gates;

architecture Behavioral of top_and_gates is
   signal tmp : std_logic; 
begin
  and_1 : entity my_library.and_gate(Circuit) 
     port map(in1 => A , in2 => B , out1 => tmp);
    
  and_2 : entity my_library.and_gate(Circuit)
     port map(in1 => C , in2 => tmp , out1 => O);
end Behavioral;
```
#### Vivado
To set the library name in Vivado you can just change by going the sources file and left click and goto **Source File properties** and change the Library tab.

![1](https://user-images.githubusercontent.com/13907836/40859043-3f51d24e-6595-11e8-8c4b-f4ba2ea8248d.png)
