## Pinout & Configuration

### System Core
*  _IWDG_: `Activated` is unchecked.
* _RCC_: _HSE_ and _LSE_ are set to `Crystal/Ceramic Resonator`, everything else is deactivated.
* _SYS_:  _Debug_ is set to `Trace Asynchronous SW` (therefore _SDMMC2_ under _Connectivity_ must be disabled and state of _Pin PB3_ must be reset).
* _WWDG_: `Activated` is unchecked.

### Analog
All ADCs and DACs are deactivated.

### Timers
All timers including RTC and LPTIM1 are deactivated.

### Connectivity
* CAN1: Deactivated.
* Can2: Deactivated.
* CAN3: Deactivated.
* ETH: _Mode_ is set to `Disable`.
* FMC: All _Modes_ are disabled.
* I2C1: Disabled.
* I2C2: Disabled.
* I2C3: Disabled.
* I2C4: Disabled.
* MDIOS: Deaktivated.
* QUADSPI: Disabled.
* SDMMC1: Disabled.
* SDMMC2: Disabled.
* SPI1: Disabled.
* SPI2: Disabled.
* SPI3: Disabled.
* SPI4: Disabled.
* SPI5: Disabled.
* SPI6: Disabled.
* UART4: Disabled.
* UART5: Disabled.
* UART7: Disabled.
* UART8: Disabled.
* USART1: _Mode_ is set to `Asynchronous`. _Hardware Flow Control (RS232)_ is disabled. _Hardware Flow Control (RS485)_ is deactivated.
* USART2: Disabled.
* USART3: Disabled.
* USART6: Disabled.
* USB_OTG_FS: Disabled.
* USB_OTG_HS: _External Phy_ is set to `Device_Only`. _Internal FS Phy_ is set to Disable. `Activate_SOF` is deactivated. `Activate_VBUS` is deactivated.

### Multimedia
* DCMI: Disabled.
* DMA2D: Deactivated.
* DSIHOST: Disabled.
* HDMI_CEC: Deactivated.
* I2S1: _Mode_ set to `Disable`.
* I2S2: _Mode_ set to `Disable`.
* I2S3: _Mode_ set to `Disable`.
* JPEG: Deactivated.
* LTDC: _Display Type_ is set to `Disable`.
* SAI1: For _SAI A_ and _SAI B Mode_ is set to `Disable`.
* SAI2: For _SAI A_ and _SAI B Mode_ is set to `Disable`.
* SPDIFRX: All _IN Selections_ are deactivated.

### Security
_RNG_ is deactivated.

### Computing
* CRC: Deactivated.
* DFSDM1: All channel are disabled.

### Middleware
* FATFS: All fields are deactivated.
* FREERTOS: Interface is set to `Disable`.
* LIBJPEG: Disabled.
* LWIP: Not available.
* MBEDTLS: Disabled.
* PDM2PCM: Not available.
* USB_DEVICE: _Class For HS IP_ is set to `Disbale`.
* USB_HOST: Not available.

## Clock Configuration

![Clock Configuration (1)](https://github.com/Martin-Guenther/STM32_Fundamentals_and_Templates/blob/master/wiki_files/st32f769_Clock_Configuration_1.PNG)
  
![Clock Configuration (2)](https://github.com/Martin-Guenther/STM32_Fundamentals_and_Templates/blob/master/wiki_files/st32f769_Clock_Configuration_2.PNG)
