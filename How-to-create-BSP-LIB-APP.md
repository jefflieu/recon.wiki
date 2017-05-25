This process applies to all versions of recon.
Platform recon_0 is used as an example

# Create BSP
    sw/recon_0$ make generate_bsp
This command can be used to create a fresh bsp or update the current bsp. This command looks for SOPCINFO file in the corresponding hw/<platform> directory.

# Create LIB
sw/recon_0$ make generate_lib
Library are our driver for our custom peripherals

# Create APP
sw/recon_0$ make generate_app APP_NAME=my_app

# Create Programming file
sw/recon_0$ make pof APP_NAME=my_app BOARD_NAME=bemicro_max10