# Example Project 2 : LED Blinker
Design HDL code that will blink an LED at a specified frequency of 250ms(4 Hz), 500ms(2 Hz), 1000ms(1 Hz), or 2000ms(1/2 Hz). For each of the blink frequencies, the LED will be set to 50% duty cycle (it will be on half the time). The LED frequency will be chosen via two switches which are inputs to the FPGA. There is an additional switch called LED_EN that needs to be ‘1’ to turn on the LED. The FPGA will be driven by a 50 MHz oscillator( basically the CLK is 50 MHz = 20ns).


![untitled diagram](https://user-images.githubusercontent.com/13907836/41018056-ccb965dc-690c-11e8-97e3-a290c00382bf.png)
![untitled diagram 1](https://user-images.githubusercontent.com/13907836/41018911-252c168e-6911-11e8-863f-889054b23491.png)
![untitled diagram 2](https://user-images.githubusercontent.com/13907836/41019462-9d9ceee8-6913-11e8-91ad-5807f7bd6c64.png)
![led_blink_block_diagram](https://user-images.githubusercontent.com/13907836/41019565-0289f346-6914-11e8-9954-232a1160c9d7.png)

## Part 1: Design of VHDL


## Test-Bench Results
![screenshot at 2018-06-06 21-22-07](https://user-images.githubusercontent.com/13907836/41078151-cfaa231c-69cf-11e8-801e-c523c82f0dc6.png)
