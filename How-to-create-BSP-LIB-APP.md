# FPGA-based embedded system 
![FPGA Embedded System Design](https://i0.wp.com/blog.jayvee-store.com/wp-content/uploads/2017/04/FPGA-based-Embedded-Design-1-e1492215294838.png?ssl=1)
This process applies to all versions of recon.
Platform recon_0 is used as an example

# Create BSP
    sw/recon_0$ make generate_bsp
This command can be used to create a fresh bsp or reset the current bsp. This command looks for SOPCINFO file (which is the hardware description file) in the corresponding hw/recon_0 directory.

# Edit BSP

# Update BSP
    sw/recon_0$make update_bsp
This command regenerate the  

# Create LIB
sw/recon_0$ make generate_lib
Library are our driver for our custom peripherals

# Create APP
sw/recon_0$ make generate_app APP_NAME=my_app

# Create Programming file
sw/recon_0$ make pof APP_NAME=my_app BOARD_NAME=bemicro_max10