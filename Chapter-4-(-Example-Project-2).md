# Example Project 2 : LED Blinker
Design HDL code that will blink an LED at a specified frequency of 250ms(4 Hz), 500ms(2 Hz), 1000ms(1 Hz), or 2000ms(1/2 Hz). For each of the blink frequencies, the LED will be set to 50% duty cycle (it will be on half the time). The LED frequency will be chosen via two switches which are inputs to the FPGA. There is an additional switch called LED_EN that needs to be ‘1’ to turn on the LED. The FPGA will be driven by a 50 MHz oscillator( basically the CLK is 50 MHz = 20ns).


![untitled diagram](https://user-images.githubusercontent.com/13907836/41018056-ccb965dc-690c-11e8-97e3-a290c00382bf.png)
![untitled diagram 1](https://user-images.githubusercontent.com/13907836/41018911-252c168e-6911-11e8-863f-889054b23491.png)
![untitled diagram 2](https://user-images.githubusercontent.com/13907836/41019462-9d9ceee8-6913-11e8-91ad-5807f7bd6c64.png)
![led_blink_block_diagram](https://user-images.githubusercontent.com/13907836/41019565-0289f346-6914-11e8-9954-232a1160c9d7.png)

## Led_blink.VHD
``` vhdl
-- Integer Types: 
--               NATURAL  : is a subtype that limits the range from 0 to +2147483647.
--               POSITVES : is a subtype that covers 1 to 2147483647.
--               INTEGERS : is a data type that covers integer values from -2147483647 to +2147483647.

-- <= is for signals, := is for variables, except for initial values that both use :=

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.NUMERIC_STD.ALL; -- for the signed, unsigned types and arithmetic ops

entity led_blink is
    Port ( 
        i_clock :    in STD_LOGIC;
        i_enable :   in STD_LOGIC;
        i_switch_1 : in STD_LOGIC;
        i_switch_2 : in STD_LOGIC;
        o_led :      out STD_LOGIC);
end led_blink;

architecture rtl of led_blink is
    -- Constants to create the frequencies needed:
    -- Formula is: ((Clock) Hz / (desired freq) Hz * 50% duty cycle) - 1 
    -- 4   Hz: 50,000,000 / 4   * 0.5 =  6,249,999
    -- 2   Hz: 50,000,000 / 2   * 0.5 = 12,499,999
    -- 1   Hz: 50,000,000 / 1   * 0.5 = 24,999,999
    -- 1/2 Hz: 50,000,000 / 1/2 * 0.5 = 49,999,999
    constant freq_4Hz     : natural := 6249999;
    constant freq_2Hz     : natural := 12499999;
    constant freq_1Hz     : natural := 24999999;
    constant freq_1_2Hz   : natural := 49999999;

    -- These signals will be the counters:
    signal cntr_4Hz     : natural range 0 to freq_4Hz; -- Range : will find the corrent number of bits 
    signal cntr_2Hz     : natural range 0 to freq_2Hz;
    signal cntr_1Hz     : natural range 0 to freq_1Hz;
    signal cntr_1_2Hz   : natural range 0 to freq_1_2Hz;

    -- These signals will toggle at the frequencies needed:
    signal toggle_4Hz   : std_logic := '0';
    signal toggle_2Hz   : std_logic := '0';
    signal toggle_1Hz   : std_logic := '0';
    signal toggle_1_2Hz : std_logic := '0';

    -- Frequency Output
    signal o_led_sel : std_logic := '0'; 
begin

    -- Output
    o_led <= o_led_sel and i_enable;

    -- Mux
    o_led_sel <= toggle_4Hz   when(i_switch_1 = '0' and i_switch_2 = '0') else
                 toggle_2Hz   when(i_switch_1 = '0' and i_switch_2 = '1') else
                 toggle_1Hz   when(i_switch_1 = '1' and i_switch_2 = '0') else
                 toggle_1_2Hz when(i_switch_1 = '1' and i_switch_2 = '1') else
                 '0';

    -- All processes toggle a specific signal at a different frequency.
    process_4Hz : process (i_clock) is
    begin 
        if rising_edge(i_clock) then
            if cntr_4Hz = freq_4Hz then
                toggle_4Hz <= not toggle_4Hz;
                cntr_4Hz <= 0;
            else 
                cntr_4Hz <= cntr_4Hz + 1;
            end if;
        end if;
    end process process_4Hz;

    process_2Hz : process (i_clock) is
    begin 
        if rising_edge(i_clock) then
            if cntr_2Hz = freq_2Hz then
                toggle_2Hz <= not toggle_2Hz;
                cntr_2Hz <= 0;
            else 
            cntr_2Hz <= cntr_2Hz + 1;
            end if;
        end if;
    end process process_2Hz;

    process_1Hz : process (i_clock) is
    begin 
        if rising_edge(i_clock) then
            if cntr_1Hz = freq_1Hz then
                toggle_1Hz <= not toggle_1Hz;
                cntr_1Hz <= 0;
            else 
                cntr_1Hz <= cntr_1Hz + 1;
            end if;
        end if;
    end process process_1Hz;

    process_1_2Hz : process (i_clock) is
    begin 
        if rising_edge(i_clock) then
            if cntr_1_2Hz = freq_1_2Hz then
                toggle_1_2Hz <= not toggle_1_2Hz;
                cntr_1_2Hz <= 0;
            else 
                cntr_1_2Hz <= cntr_1_2Hz + 1;
            end if;
        end if;
    end process process_1_2Hz;

end rtl;
```
## Led_blink_TB.VHD
```vhdl
--type Time is range --implementation defined-- ;
--  units
--     fs;            -- femtosecond
--     ps  = 1000 fs; -- picosecond
--     ns  = 1000 ps; -- nanosecond
--     us  = 1000 ns; -- microsecond
--     ms  = 1000 us; -- millisecond
--     sec = 1000 ms; -- second
--     min = 60  sec; -- minute
--     hr  = 60  min; -- hour
--  end units;

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.NUMERIC_STD.ALL; -- for the signed, unsigned types and arithmetic ops

entity led_blink_tb is
end led_blink_tb;

architecture behave of led_blink_tb is

  -- 50 MHz = 20 nanoseconds period
  constant CLOCK_PERIOD : time := 20 ns; 

  -- Initial values for I/O
  signal CLOCK     : std_logic := '0';
  signal ENABLE    : std_logic := '0';
  signal SWITCH_1  : std_logic := '0';
  signal SWITCH_2  : std_logic := '0';
  signal led_out   : std_logic; 
  
  -- Component declaration for the Unit Under Test (UUT)
  component led_blink is
    port (
      i_clock     : in  std_logic;
      i_enable    : in  std_logic;
      i_switch_1  : in  std_logic;
      i_switch_2  : in  std_logic;
      o_led       : out std_logic);
  end component led_blink;
begin
    -- Instantiate the Unit Under Test (UUT)
    UUT : led_blink
    port map (
      i_clock     => CLOCK,
      i_enable    => ENABLE,
      i_switch_1  => SWITCH_1,
      i_switch_2  => SWITCH_2,
      o_led => led_out
    );

    -- Clock Generator
    p_CLK_GEN : process is
    begin
        wait for CLOCK_PERIOD / 2;
        CLOCK <= not CLOCK;
    end process p_CLK_GEN; 

    -- main testing
    process begin
        ENABLE <= '0';
        wait for 5 sec;

        ENABLE <= '1';
        wait for 5 sec;

        SWITCH_1 <= '0';
        SWITCH_2 <= '0';
        wait for 5 sec;
    
        SWITCH_1 <= '0';
        SWITCH_2 <= '1';
        wait for 5 sec;
    
        SWITCH_1 <= '1';
        SWITCH_2 <= '0';
        wait for 5 sec;
    
        SWITCH_1 <= '1';
        SWITCH_2 <= '1';
        wait for 5 sec;

        ENABLE <= '0';
  end process;
end behave;
```



## Test-Bench Results
![screenshot at 2018-06-06 21-22-07](https://user-images.githubusercontent.com/13907836/41078151-cfaa231c-69cf-11e8-801e-c523c82f0dc6.png)
