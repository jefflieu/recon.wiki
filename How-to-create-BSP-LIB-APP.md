This process applies to all versions of recon.
Go to software platform directory

# Create BSP
sw/recon_0$ make generate_bsp

# Create LIB
sw/recon_0$ make generate_lib

# Create APP
sw/recon_0$ make generate_app APP_NAME=my_app

# Create Programming file
sw/recon_0$ make pof APP_NAME=my_app BOARD_NAME=bemicro_max10