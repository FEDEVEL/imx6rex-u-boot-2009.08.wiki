The Pads, which function will be changed, needs to be first checked first in
```
~/tlib/rpm/BUILD/u-boot-2009.08/include/asm/arch-mx6/mx6_pins.h
```

List of checking:
* SATA was not changed
* UART checked (right pad for desired function)  (was already working)
* I2C:
I2C1 set up correctly
I2C2 set up correctly

Provided changes: in function setup_i2c()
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

NAND is not used.










