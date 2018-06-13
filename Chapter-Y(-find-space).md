# Relational Operator
Six relational operators are defined in the VHDL standard: = (equal to), /= (not equal to),
< (less than), <= (less than or equal to), > (greater than), and >= (greater than or equal to).
**These operators compare operands of the same data type and return a value of the boolean**
**data type**

# Arithmetic operators
In the VHDL standard, arithmetic operations are defined for the integer data type and
for the natural data type, which is a subtype of integer containing zero and positive
integers. We usually prefer to have more control in synthesis and define the exact number
of bits and format.The IEEE numeric-std package is developed
for this purpose.

# Combinational Logic
``` when```  statement is priority logic  
``` vhdl
b <= "1000" when a = "00" else 
     "0100" when a = "01" else 
     "0010" when a = "10" else 
     "0001" when a = "11";

```
``` with```  statement is concurrent logic  
```vhdl
architecture behave of ex_select is
 
  signal r_Index   : integer := 2;
  signal w_One_Hot : std_logic_vector(3 downto 0);
   
begin
 
  with r_Index select
    w_One_Hot <= "0000" when 0,
                 "0001" when 1,
                 "0010" when 2,
                 "0100" when 3,
                 "1000" when 4,
                 "0000" when others; -- default value
end behave;
```

``` '1' ``` - binary one

``` '0' ``` - binary zero


``` vhdl

1)Using the keyword "array".  

--first example
type array_type1 is array (0 to 3) of integer; --first define the type of array.
signal array_name1 : array_type1;  --array_name1 is a 4 element array of integers.

--second example
--first define the type of array.
type array_type2 is array (0 to 3) of std_logic_vector(11 downto 0); 
--array_name2 is a 4 element array of 12-bit vectors.
signal array_name2 : array_type2;   

```

![vector-addressing-1024x537](https://user-images.githubusercontent.com/13907836/41318324-d56665aa-6e4c-11e8-8552-fd6d4a983dce.png)


# Same Thing
![screenshot at 2018-06-12 21-29-24](https://user-images.githubusercontent.com/13907836/41330345-c9cb504e-6e87-11e8-837a-5e73cdb6bc72.png)
![screenshot at 2018-06-12 21-29-35](https://user-images.githubusercontent.com/13907836/41330361-db9c36d0-6e87-11e8-95ca-918ae52e7f70.png)
