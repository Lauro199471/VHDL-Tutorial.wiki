# Test Benching
After code is developed, it can be simulated in a host computer to verify the correctness of the circuit operation and can be synthesized to a physical device. We create a special program, known as a **testbench**, to mimic a physical lab bench. The **uut** label is the unit under test.

![untitled diagram](https://user-images.githubusercontent.com/13907836/40859648-612f2dce-6597-11e8-8c10-8911cf645769.png)

#### Top_And_gate_tb.vhd
``` vhdl
library IEEE;
use IEEE.Std_logic_1164.all;
use IEEE.Numeric_Std.all;

entity Top_And_gate_tb is
end;

architecture bench of Top_And_gate_tb is

  component top_And_gate
      Port ( A : in  STD_LOGIC;
             C : in  STD_LOGIC;
             B : in  STD_LOGIC;
             X : out STD_LOGIC;
             Y : out STD_LOGIC);
  end component;

  signal A: STD_LOGIC;
  signal C: STD_LOGIC;
  signal B: STD_LOGIC;
  signal X: STD_LOGIC;
  signal Y: STD_LOGIC;

begin

  uut: Top_And_gate port map ( A => A,
                               C => C,
                               B => B,
                               X => X,
                               Y => Y );

  stimulus: process
  begin
  
    -- Put initialisation code here
    A <= '0';
    B <= '0';
    wait for 10 ns;
    
    A <= '0';
    B <= '1';
    wait for 10 ns;
    
    A <= '1';
    B <= '0';
    wait for 10 ns;
    
    A <= '1';
    B <= '1';
    wait for 10 ns;
    
    A <= '0';
    B <= '0';
    -- Put test bench stimulus code here

    wait;
  end process;


end;
 ```
#### Waveforms
![screenshot at 2018-06-01 12-38-37](https://user-images.githubusercontent.com/13907836/40860043-bb11a73a-6598-11e8-98a4-139126c4fbcd.png)

# Look at Example Project 1 for the complete code and Vivado project