Note: This list are changed provided by mm, previous changed made by rf are not described here.
###Location of changed files:
The file for the iMX6 Rex U-boot config is located at (in Ubuntu 9.04 for Freescale iMX6):
```
~/tlib/rpm/BUILD/u-boot-2009.08/board/freescale/mx6q_rex/mx6q+rex.c
```
Config header file is located at:
```
~/tlib/rpm/BUILD/u-boot-2009.08/include/configs/mx6q_rex.h
```
When changing function of a pin always copy a string from h file:
```
~/tlib/rpm/BUILD/u-boot-2009.08/include/asm/arch-mx6/mx6_pins.h
```
List of checking:
* SATA was not changed
* UART checked (right pad for desired function)  (was already working)
* I2C:
I2C1 set up correctly
I2C2 set up correctly
##Provided changes:
###I2C
####setup_i2c()
changed name of I2C3 macros:
```
#define I2C3_SCL_GPIO3_3_BIT_MASK   (1 << 3)
#define I2C3_SDA_GPIO3_6_BIT_MASK   (1 << 6)
```
I2C3 setup has been moved in Rex to another pad:
used pad D24 (Ball Name: EIM_D18) as I2C3_SDA:
used pad F21 (Ball Name: EIM_D17) as I2C3_SCL
This pad for iMX6Q u-bbot version is not used, but in iMX6DL version is used in setup_epdc_power (which don't affect Q version, but in future needs to be updated; it was mark as a note).
```
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_D18__I2C3_SDA);
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_D17__I2C3_SCL);
```
####mx6q_i2c_gpio_scl_direction() and mx6q_i2c_gpio_sda_direction()
The functions are used to recovery I2C when special occurrence happened. Changed base address from GPIO1_BASE_ADDR (location of the old pad) to GPIO3_BASE_ADDR (new location).
```
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_D17__GPIO_3_17);
reg = readl(GPIO3_BASE_ADDR + GPIO_GDIR);
writel(reg, GPIO3_BASE_ADDR + GPIO_GDIR);
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_D18__GPIO_3_18);
```
####mx6q_i2c_gpio_scl_set_level() and mx6q_i2c_gpio_sda_set_level()
Changed base address.
####mx6q_i2c_gpio_check_sda() and mx6q_i2c_gpio_sda_set_level()
Changed base address.
###PMIC
####setup_pmic_voltages()
Deleted - is used for pmic, which is not used in design.
###SPI
####s32 spi_get_cfg() and spi_io_init
Updated by RF.
### NAND
Not used - deleted from c file and also from h.
###MMC
####struct fsl_esdhc_cfg usdhc_cfg
Interface SD1 and SD4 not used - deleted.
To the SD2 interface added data signals 4-7 and SD2_ACT.
```
iomux_v3_cfg_t usdhc2_pads[] = {
	MX6Q_PAD_SD2_CLK__USDHC2_CLK,
	MX6Q_PAD_SD2_CMD__USDHC2_CMD,
	MX6Q_PAD_SD2_DAT0__USDHC2_DAT0,
	MX6Q_PAD_SD2_DAT1__USDHC2_DAT1,
	MX6Q_PAD_SD2_DAT2__USDHC2_DAT2,
	MX6Q_PAD_SD2_DAT3__USDHC2_DAT3,
	MX6Q_PAD_NANDF_D4__USDHC2_DAT4,
	MX6Q_PAD_NANDF_D5__USDHC2_DAT5,
	MX6Q_PAD_NANDF_D6__USDHC2_DAT6,
	MX6Q_PAD_NANDF_D7__USDHC2_DAT7,
	MX6Q_PAD_GPIO_6__USDHC2_LCTL,
};
```
The SD2 intefrace was set to the 4 bit operation. If problems occurs, change it to the 8bit operation in header config file (disable comment for this line):
```
#define CONFIG_MMC_8BIT_PORTS   0x2
```
SD3 interface - removed data signals 4-7.

Define number of the used MMC (in config file):
```
#define CONFIG_SYS_FSL_USDHC_NUM        2
```
####usdhc_gpio_init()
Updated number of the SD interfaces for Rex (SD2 and SD3) - was deleted branches for the unused interfaces (SD1 and SD4).
###EPDC
EPDC function within directive CONFIG_MXC_EPDC was deleted.
###LVDS
####setup_lvds_poweron()
TODO: Signals LVDS_EN and LVDS_BLON as enable signals. They are outputs of the I2C GPIO Expander. Define use of this chip according to this file:
```
u-boot-2009.08/include/configs/XPEDITE5170.h:#define CONFIG_PCA953X
```
CABC_EN1 is not used - it will not be initialized. Disabling function of this signal was also removed.
###CPU GPIO
TODO: Need to set CPU GPIO pins.
###Machine type
To the file mach-types.h added the iMX6 Rex directive:
```
#define MACH_TYPE_MX6Q_REX             4777
```
and is printed in board init function
###Variant
####mx6_rex_board_rev_name()
Created - read the value of variant resistors.
Changed used pin function:
```
iomux_v3_cfg_t enet_reset = (MX6Q_PAD_EIM_D23__GPIO_3_23 & ~MUX_PAD_CTRL_MASK) | MUX_PAD_CTRL(0x48);
iomux_v3_cfg_t enet_reset = (MX6Q_PAD_EIM_D23__GPIO_3_23 & ~MUX_PAD_CTRL_MASK) | MUX_PAD_CTRL(PAD_CTL_SPEED_LOW + PAD_CTL_DSE_240ohm);
```
The default setting of the GPIO pins is a input direction - ok. To get correct value of the variant resistors disable pull up for this pins (PKE = 0).
```
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_A17__GPIO_2_21 & MUX_PAD_CTRL(~PAD_CTL_PKE)); // board variant 0
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_A16__GPIO_2_22 & MUX_PAD_CTRL(~PAD_CTL_PKE)); // board variant 1
```
Read the input register of GPIO2:
```
reg = readl(GPIO2_BASE_ADDR + GPIO_PSR);
```
Get the variant number:
```
ret = (reg & (1<<21)) >> 21; // board variant 0
ret += (reg & (1<<22)) >> 21; // board variant 1
```