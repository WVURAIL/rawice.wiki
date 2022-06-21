To run the ICE Board, open 2 terminals. 

In the first, go to the following directory 

`/home/wvurail/CHIME-repos/pychfpga_board52/pychfpga/`

and then run the following command

`./raw_acq.py`

Once the raw_acq.py begins to run, go to the second terminal. Go to the same directory

`/home/wvurail/CHIME-repos/pychfpga_board52/pychfpga/`

and run the following command

`./fpga_master.py ../../../repos/tone_ops/configs/pychfpga/config_weathertop_shuffle.yaml:jfc.GBO`

This first argument starts the data acquisition of the ICE Board according to the configuration given by the second argument. 

Note: if you want to change how often the data is taken, go into the configuration file (config_weathertop_shuffle.yaml) and edit the variable called `hd5f_capture_refresh_time` located on line 458.
