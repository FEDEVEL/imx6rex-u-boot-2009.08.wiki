The file for the iMX6 Rex U-boot config is located at (in Ubuntu 9.04 for Freescale iMX6):
```
tlib/rpm/BUILD/u-boot-2009.08/board/freescale/mx6q_rex/mx6q+rex.c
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

###Provided changes:
In function setup_i2c()
changed name of I2C3 macros:
```
#define I2C3_SCL_GPIO3_3_BIT_MASK   (1 << 3)
#define I2C3_SDA_GPIO3_6_BIT_MASK   (1 << 6)
```

* I2C3 setup has been changed:
used pad F21 (Ball Name: EIM_D17) as I2C3_SCL
colision - this pad for iMX6Q version is not used, but in iMX6DL version is used in setup_epdc_power (which don't affect Q version, but after is this pad forced to output - it was set as comment)
```
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_D17__I2C3_SCL);
```
used pad D24 (Ball Name: EIM_D18) as I2C3_SDA:
```
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_D18__I2C3_SDA);
```
Setting I2C3 in functions mx6q_i2c_gpio_scl_direction() and mx6q_i2c_gpio_sda_direction() has been also changed. They are use to recovery I2C when special occurrence happens. Changed base address from GPIO1_BASE_ADDR (old pad) to GPIO3_BASE_ADDR.
```
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_D17__GPIO_3_17);
reg = readl(GPIO3_BASE_ADDR + GPIO_GDIR);
writel(reg, GPIO3_BASE_ADDR + GPIO_GDIR);
mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_D18__GPIO_3_18);
```

In functions mx6q_i2c_gpio_scl_set_level(), mx6q_i2c_gpio_sda_set_level() changed base address.
In functions mx6q_i2c_gpio_check_sda(), mx6q_i2c_gpio_sda_set_level() changed base address.

Function setup_pmic_voltages() was deleted. Is used for pmic, which we is not used in design. This ic pmic used same i2c address as used in this function.)

Function s32 spi_get_cfg(), spi_io_init updated by RF.

NAND is not used - deleted from c file and also from h.

Beware SATA #define is commented in h file.

MMC deleted not used (SD1 and SD4).
To SD2 added data signals 4-7. Added also SD2_ACT.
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
Deleted definition of signals SD3_DATA4-7.

SD2 was set to 4 bit operation. It this will work try to set this setting to 
```
#define CONFIG_MMC_8BIT_PORTS   0x2
```
and test it with 4bit SD card.

Set proper number of MMC devices with changing the directive:
```
#define CONFIG_SYS_FSL_USDHC_NUM        2
```

Function usdhc_gpio_init() has been updated to number of SD intrfaces for iMX6 Rex (2) - was deleted case branches for not used interfaces (SD1 and SD4).

EPDC function within directive CONFIG_MXC_EPDC was deleted.

Need to be updated: in function setup_lvds_poweron() need to be set signals LVDS_EN and LVDS_BLON as enable signals. They are outputs of GPIO expander. Define use of expander similarily like in this file:
```
u-boot-2009.08/include/configs/XPEDITE5170.h:#define CONFIG_PCA953X
```

Need to set CPU GPIO pins.

LVDS:
CABC_EN1 is not used by iMX6 Rex - it will not be initialized. Also was deleted it's disabling

Added to mach-types.h iMX6 Rex directive:
```
#define MACH_TYPE_MX6Q_REX             4777
```
and used in board init.

Created function mx6_rex_board_rev_name() which read values of variant resistors.
Need to configure pins as GPIO pins first:

Changing Mux pad control of pad: Create updated definition of pad function:

```
iomux_v3_cfg_t enet_reset = (MX6Q_PAD_EIM_D23__GPIO_3_23 & ~MUX_PAD_CTRL_MASK) | MUX_PAD_CTRL(0x48);
iomux_v3_cfg_t enet_reset = (MX6Q_PAD_EIM_D23__GPIO_3_23 & ~MUX_PAD_CTRL_MASK) | MUX_PAD_CTRL(PAD_CTL_SPEED_LOW + PAD_CTL_DSE_240ohm);
```
First cleared with mask MUX_PAD_CTRL and then set with new value. Use predefined constants from iomux-v3.h file instead of single number. When there is only need to set a few parameters and let another as they are, you don't need to clear all settings with & ~MUX_PAD_CTRL_MASK.

Gpio pins are default set as inputs. To get correct value of variant disable pull up (PKE = 0 in IOMUXC_SW_PAD_CTL_PAD_EIM_ADDR17 and IOMUXC_SW_PAD_CTL_PAD_EIM_ADDR16.
```
int mx6_rex_board_rev_name(void)
{
	u32 reg;
	int ret;

	// iMX6 Rex: setting GPIO function of pad; disabling internal pull up
	mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_A17__GPIO_2_21 & MUX_PAD_CTRL(~PAD_CTL_PKE)); // board variant 0
	mxc_iomux_v3_setup_pad(MX6Q_PAD_EIM_A16__GPIO_2_22 & MUX_PAD_CTRL(~PAD_CTL_PKE)); // board variant 1
	reg = readl(GPIO2_BASE_ADDR + GPIO_PSR);

	ret = (reg & (1<<21)) >> 21; // board variant 0
	ret += (reg & (1<<22)) >> 21; // board variant 1
	
	return ret;
}
```