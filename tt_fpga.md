(this page needs cleanup.  later.  maybe.)

Steps to put this project onto the TT FPGA Demoboard.

1. https://tinytapeout.com/guides/fpga-breakout/ 
1. install tools https://github.com/CarlFK/pici/blob/main/tools/ttfpga/setup.sh
1. one of these:
1. `git clone https://github.com/TinyTapeout/ttsky25b-factory-test.git ftest`
1. `git clone https://github.com/CarlFK/tt-tt-ta-sc-timing`
1. Get the verilog from wokwi:
1. https://wokwi.com/projects/479633362230032385  
1. hack the url - add api and verilog https://wokwi.com/api/projects/479633362230032385/verilog
1. wget/save to src/tt_um_wokwi_479633362230032385.v
1. ../tt/tt_fpga.py configure --upload --port /dev/ttyACM3 --set-default --clockrate 1

Connect scope probe to OUT3 

mpremote 

```
from ttboard.mode import RPMode
tt.mode = RPMode.ASIC_RP_CONTROL
tt.ui_in.value = 0b00111100
tt.clock_project_PWM(1)
```
