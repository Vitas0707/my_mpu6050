# 基于STM32的MPU6050DMP库移植

## 核心修改
### inv_mpu.h
![示例](./assets/image03.png)
```c
struct int_param_s {
    void *arg;
};
```

### inv_mpu.c
1. 删除其他所有与MPU6050和STM32无关的定义，如图：
![示例](./assets/image01.png)
2. 添加STM32相关的定义和库
```c
#define MPU6050
#include "main.h"
extern I2C_HandleTypeDef hi2c1;
#define i2c_write(dev_addr,reg_addr,data_size,p_data) \
HAL_I2C_Mem_Write(&hi2c1, dev_addr, reg_addr, I2C_MEMADD_SIZE_8BIT, p_data, data_size, 1000)
#define i2c_read(dev_addr,reg_addr,data_size,p_data) \
HAL_I2C_Mem_Read(&hi2c1, dev_addr, reg_addr, I2C_MEMADD_SIZE_8BIT, p_data, data_size, 1000)
#define delay_ms(num_ms) HAL_Delay(num_ms)
#define get_ms(count) do{ *count = HAL_GetTick(); } while(0)
#define log_i(...) do{}while(0)
#define log_e(...) do{}while(0)
#define fabs fabsf
#define min(a,b) ((a<b)?a:b)
```
3. **注意**：`.addr`的地址需要左移一位变为`0xdo`
![示例](./assets/image05.png)
4. **注意**：由于没有添加磁力计，需要去掉自检函数`mpu_run_self_test`中的`result |= 0x04`
![示例](./assets/image02.png)

### inv_mpu_dmp_motion_driver.c
1. 同理删掉其他无关定义，添加mpu6050和stm32的定义
![示例](./assets/image04.png)
```c
#include "main.h"
extern I2C_HandleTypeDef hi2c1;
#define delay_ms    HAL_Delay
#define get_ms(p)  do{*p = HAL_GetTick();} while(0)
#define log_i(...)     do {}while(0)
#define log_e(...)     do {}while(0)
```

2. 将`__no_operation();`函数换成`__NOP();`函数