## UART
A global UART handle must be instantiated and UART must be initialized before it can be used.
```
UART_HandleTypeDef huart1;  // this handle is created by STM32CubeMX
...
MX_USART1_UART_Init();
```
The function `MX_USART1_UART_INIT()` is defined by STM32CubeMX. It can look like this:
```
static void MX_USART1_UART_Init(void)
{
  huart1.Instance = USART1;
  huart1.Init.BaudRate = 115200;
  huart1.Init.WordLength = UART_WORDLENGTH_8B;
  huart1.Init.StopBits = UART_STOPBITS_1;
  huart1.Init.Parity = UART_PARITY_NONE;
  huart1.Init.Mode = UART_MODE_TX_RX;
  huart1.Init.HwFlowCtl = UART_HWCONTROL_NONE;
  huart1.Init.OverSampling = UART_OVERSAMPLING_16;
  huart1.Init.OneBitSampling = UART_ONE_BIT_SAMPLE_DISABLE;
  huart1.AdvancedInit.AdvFeatureInit = UART_ADVFEATURE_NO_INIT;
  if (HAL_UART_Init(&huart1) != HAL_OK)
  {
    Error_Handler();
  }
}
```
To send a message over UART th function `HAL_UART_Transmit()` is used.
```
uint8_t msg[] = "Hallo World\n\r";
HAL_UART_Transmit(&huart1, msg, sizeof(msg), HAL_MAX_DELAY);
```
It is also possible to use **DMA for the UART transmission**. Therefore a `Memory to Peripheral` DMA stream with _Mode_ set to `Normal` is created with CubeMX. CubeMX creates a DMA handle that must be linked to the UART handle with `__HAL_LINKDMA()`. After that `HAL_UART_Transmit_DMA()` can be used to transmit data.
```
int main(void)
{
  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();
  MX_DMA_Init();
  MX_USART1_UART_Init();
  /* USER CODE BEGIN 2 */
  __HAL_LINKDMA(&huart1, hdmatx, hdma_usart1_tx);
  uint8_t data_buffer[1024];
  process_data(data_buffer, sizeof(data_buffer)); // do something with the data in data_buffer
  HAL_UART_Transmit_DMA(&huart1, data_buffer, sizeof(data_buffer));
  while(1)
  {
    asm("nop");
  }
}
```
  
If a **continuous stream of data** should be transmitted via UART, it is necessaey to use DMA to copy the data into the memory of the UART peripheral.
Therefore CubeMX is used to set up a `Memory to Peripheral` DMA stream with _Mode_ set to `Circular`. The `DMAX streamY global interrupt`must be activated (NVIC). Here X is the number of the DMA peripheral and Y is the number of the stream.  
Now two callbacks must be implemented. The `HAL_UART_TxCpltCallback()` and the `HAL_UART_TxHalfCpltCallback()` function. `HAL_UART_TxHalfCpltCallback()` gets called when the first half of the transmit buffer has been transmitted and `HAL_UART_TxCpltCallback()` gets called when the complete transmit buffer has been transmitted.
```
void HAL_UART_TxHalfCpltCallback(UART_HandleTypeDef *huart)
{
  // update first half of data buffer
}

void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart)
{
  // update second half of data buffer
}
```
The transmission is started with `HAL_UART_Transmit_DMA(&huart1, data_buffer, sizeof(data_buffer))`. When the first half is transmitted, `HAL_UART_TxHalfCpltCallback()` gets called and updates the part of the data buffer that has already been transmitted. After the second half of the data_buffer has been transmitted, `HAL_UART_TxCpltCallback()` gets called and updates the rest of the data buffer. Because _Mode_ is set to `Circular`, this process repeats again and again.

## DMA
There are two DMA controllers in the STM32F7. They can perform memory-to-peripheral, peripheral-to-memory and controller_2 can also perform memory-to-memory operations.
### Memory-to-Memory
For a memory-to-memory DMA operation, in CubeMX under _System Core_ -> _DMA_ -> _DMA2_ a new `MEMTOMEM` DMA request is added. A memory-to-memory operation can then be performed as follows.
```
HAL_DMA_Start(&hdma_memtomem_dma2_stream0, (uint32_t)buffer_1, (uint32_t)buffer_2,
              sizeof(buffer_1) / sizeof(buffer_1[0]));                             // starts data transfer
  
do_other_stuff();                                                                  // does not need the data in buffer_2
  
HAL_DMA_PollForTransfer(&hdma_memtomem_dma2_stream0, HAL_DMA_FULL_TRANSFER,
                        HAL_MAX_DELAY);                                            // waits for the transfer to be completed
  
process_buffer_2();                                                                // needs the data in buffer_2
```
Of course it is not efficient to poll until the transfer is completed. It is better to use the interrupt version.  
  
Further readings about DMA:  
https://visualgdb.com/tutorials/arm/stm32/dma/  
https://www.st.com/resource/en/application_note/dm00046011-using-the-stm32f2-stm32f4-and-stm32f7-series-dma-controller-stmicroelectronics.pdf
  
## USB (Device)
USB is a large topic. Here I will only put down some important things to remember.  
When you want to implement a USB device, you chooses one of the usb classes in _STM32CubeMX_ -> _Middleware_ -> _USB_DEVICE_. Therefore USB must be activated under _Connectivity_.
  
### Audio Device Class 1.0
```
__ALIGN_BEGIN uint8_t device_descriptor[18] __ALIGN_END =
{
    0x12,  // bLength (in bytes)
    0x01,  // bDescriptorType (0x01 = device descriptor)
    LOBYTE(0x0200),  // bcdUSB (USB Specification Release Number, here
    HIBYTE(0x0200),  // USB 2.0, first low byte, then high byte)
    0x00,  // bDeviceClass (device defined at Interface level)
    0x00,  // bDeviceSubClass (unused)
    0x00,  // bDeviceProtocol (unused)
    64,    // bMaxPacketSize (Maximum packet size for
           // endpoint zero, only 8, 16, 32, or 64 are valid)
    LOBYTE(0xAFFE),  // idVendor (assigned by the USB-IF) low byte
    HIBYTE(0xAFFE),  // idVendor high byte
    LOBYTE(0xE6FE),  // idProduct (assigned by the manufacturer) low byte
    HIBYTE(0xE6FE),  // idProduct high byte
    LOBYTE(0x0020),  // bcdDevice (Device release number) low byte
    HIBYTE(0x0020),  // bcdDevice high byte, here v0.1
    1,     // Index of manufacturer  strings
    2,     // Index of product string
    3,     // Index of serial number string
    1      // bNumConfigurations (Number of possible configurations)
};

__ALIGN_BEGIN uint8_t language_descriptor[4] __ALIGN_END =
{
  4,
  3,
  0x09,
  0x04
};

__ALIGN_BEGIN uint8_t configuration_descriptor[100] =
{
  /* Configuration 1 */
  0x09,  /* bLength */
  0x02,  /* bDescriptorType (0x02 = configuration descriptor) */
  LOBYTE(0x0064),/* wTotalLength */
  HIBYTE(0x0064),
  0x02,  /* bNumInterfaces */
  0x01,  /* bConfigurationValue (ID of this configuration) */
  0x00,  /* iConfiguration (unused) */
  0xC0,  /* bmAttributes BUS powered */
  0x32,  /* bMaxPower = 100 mA */
  /* 09 byte */

  /* Standard Audio Control Interface Descriptor */
  0x09,  /* bLength */
  0x04,  /* bDescriptorType (interface descriptor) */
  0x00,  /* bInterfaceNumber (index of this interface) */
  0x00,  /* bAlternateSetting (index of this setting) */
  0x00,  /* bNumEndpoints (no endpoint, only control endpoint zero) */
  0x01,  /* bInterfaceClass (AUDIO) */
  0x01,  /* bInterfaceSubClass (AUDIO_CONTROL) */
  0x00,  /* bInterfaceProtocol (unused) */
  0x00,  /* iInterface (unused) */
  /* 09 byte */

  /* Class-Specific AudioControl Interface Descriptor */
  0x09,  /* bLength */
  0x24,  /* bDescriptorType (CS_INTERFACE descriptor) */
  0x01,  /* bDescriptorSubtype (header) */
  LOBYTE(0x0100),  /* bcdADC (release of the Audio Device Class Specification) */
  HIBYTE(0x0100),
  LOBYTE(0x0027),  /* wTotalLength */
  HIBYTE(0x0027),
  0x01,  /* bInCollection (number of AudioStreaming interfaces in this Audio
            Interface Collection) */
  0x01,  /* baInterfaceNr(1) (audio steaming interface 1 belongs to this
            audio control interface)*/
  /* 09 byte */

  /* Microphone - Input Terminal Descriptor */
  0x0C,  /* bLength */
  0x24,  /* bDescriptorType (CS_INTERFACE descriptor) */
  0x02,  /* bDescriptorSubtype (input terminal subtype) */
  0x01,  /* bTerminalID */
  LOBYTE(0x0201),  /* wTerminalType */
  HIBYTE(0x0201),
  0x00,  /* bAssocTerminal (0x00 = no association) */
  NUM_CHANNEL,  /* bNrChannels */
  LOBYTE(0x0000),  /* wChannelConfig (spatial locations in the cluster, */
  HIBYTE(0x0000),  /* 0x0000=undefined) */
  0x00,  /* iChannelNames (unused) */
  0x00,  /* iTerminal (unused) */
/* 12 byte */

  /*USB IN: Record output*/
  /* Output Terminal Descriptor */
  0x09,  /* blength */
  0x24,  /* bDescriptorType (CS_INTERFACE descriptor) */
  0x03,  /* bDescriptorSybtype (output terminal subtype) */
  0x02,  /* bTermialID */
  LOBYTE(0x0101),  /* wTerminalType (usb steaming) */
  HIBYTE(0x0101),
  0x00,  /* bAssocTerminal (unused) */
  0x01,  /* bSource (from input terminal) */
  //0x15,  /* bSource */
  0x00,  /* iTerminal (unused) */
/* 09 byte */

  /* USB record Standard AS Interface Descriptor
   * - Audio Streaming Zero Bandwith */
  /* Standard AS Interface Descriptor */
  0x09,  /* bLength */
  0x04,  /* bDescriptorType (interface descriptor) */
  0x01,  /* bInterfaceNumber (index of this interface) */
  0x00,  /* bAlternateSetting (index of this alternate setting) */
  0x00,  /*bNumEndpoints (no endpoint) */
  0x01,  /* bInterfaceClass (AUDIO) */
  0x02,  /* bInterfaceSubClass (AUDIO_STREAMING) */
  0x00,  /* bInterfaceProtocl (unused) */
  0x00,  /* iInterface (unused) */
  /* 09 byte */

  /* USB record Standard AS Interface Descriptors
   * - Audio streaming operational */
  /* Standard AS Interface Descriptor */
  0x09,  /* bLength */
  0x04,  /* bDescriptorType (INTERFACE descriptor) */
  0x01,  /* bInterfaceNumber (index of this interface) */
  0x01,  /* bAlternateSetting (index of this alternate setting) */
  0x01,  /* bNumEndpoints (one endpoint) */
  0x01,  /* bInterfaceClass (AUDIO) */
  0x02,  /* bInterfaceSubClass (AUDIO_STREAMING) */
  0x00,  /* bInterfaceProtocol (unused) */
  0x00,  /* iInterface (unused) */
  /* 09 byte */

  /*Class-Specific AS Interface Descriptor */
  0x07, /* bLength */
  0x24, /* bDescriptorType (CS_INTERFACE descriptor) */
  0x01, /* bDescriptorSubType (GENERAL subtype) */
  0x02,
  //0x13, /* bTerminalLink (unit id of the output terminal) */
  0x01, /* bDelay (interface delay) */
  LOBYTE(0x0001), /* wFormatTag (PCM format) */
  HIBYTE(0x0001),
  /* 07 byte */

  /* USB Audio Type I Format descriptor */
  0x0B, /* bLength */
  0x24, /* bDescriptorType (CS_INTERFACE descriptor) */
  0x02, /* bDescriptorSubType (FORMAT_TYPE subtype) */
  0x01, /* bFormatType, = type 1 format */
  NUM_CHANNEL, /* bNrChannels */
  SUBFRAME_SIZE, /* bSubFrameSize, = 2 bytes/subframe (subframe = sample) */
  BIT_RESOLUTION, /* bBitResolution */
  0x01, /* bSamFreqType, = one sample frequency */
  LOBYTE(SAMPLE_FREQ), /* tSamFreq (sample frequency of audio) */
  HIBYTE(SAMPLE_FREQ),
  0x00,
  /* 11 byte */

  /* USB record data ep  */
  /* Standard AS Isochronous Audio Data Endpoint Descriptor*/
  0x09,  /* bLength */
  0x05,  /* bDescriptorType (ENDPOINT descriptor) */
  0x81,  /* bEndpointAddress */
  0x01,  /* bmAttributes (isochronous, not shared) */
  LOBYTE(MAX_PACKET_SIZE),
  HIBYTE(MAX_PACKET_SIZE),
  //LOBYTE((SAMPLE_FREQ/1000)*NUM_CHANNEL*SUBFRAME_SIZE + 5),  /* wMaxPacketSize */
  //HIBYTE((SAMPLE_FREQ/1000)*NUM_CHANNEL*SUBFRAME_SIZE + 5),
  0x01,  /* bInterval, 0x01 = 1 packet per frame */
  0x00,  /* bRefresh (unused) */
  0x00,  /* bSyncAddress (unused) */
  /* 09 byte */

  /* Class-Specific AS Isochronous Audio Data Endpoint Descriptor*/
  0x07,  /* bLength */
  0x25,  /* bDescriptorType (CS_ENDPOINT descriptor) */
  0x01,  /* bDescriptorSubType (GENERAL subtype) */
  0x00,  /* bmAttributes (no sampling frequency control, no pitch control,
            no packet padding) */
  0x00,  /* bLockDelayUnits (unused) */
  LOBYTE(0x0000),  /* wLockDelay (unused) */
  HIBYTE(0x0000)
  /* 07 byte */
};

__ALIGN_BEGIN uint8_t qualifier_descriptor[0x0A] __ALIGN_END =
{
  0x0A,
  0x06,
  0x00,
  0x02,
  0x00,
  0x00,
  0x00,
  0x40,
  0x01,
  0x00,
};
```
  
### Audio Device Class 2.0
```
__ALIGN_BEGIN uint8_t device_descriptor[18] __ALIGN_END =
{
    0x12,  // bLength (in bytes)
    0x01,  // bDescriptorType (0x01 = device descriptor)
    LOBYTE(0x0200),  // bcdUSB (USB Specification Release Number, here
    HIBYTE(0x0200),  // USB 2.0, first low byte, then high byte)
    0xEF,  // bDeviceClass (EF = Miscellaneous)
    0x02,  // bDeviceSubClass
    0x01,  // bDeviceProtocol (combination of bDeviceSubClass=0x02 and
           //                  bDeviceProtocol=0x01 means that the interface
           //                  descriptor specifies the class and the function
           //                  doesn’t use an interface association descriptor.)
    64,    // bMaxPacketSize (Maximum packet size for
           // endpoint zero, only 8, 16, 32, or 64 are valid)
    LOBYTE(0xAFFF),  // idVendor (assigned by the USB-IF) low byte
    HIBYTE(0xAFFF),  // idVendor high byte
    LOBYTE(0xF5FF),  // idProduct (assigned by the manufacturer) low byte
    HIBYTE(0xF5FF),  // idProduct high byte
    LOBYTE(0x0050),  // bcdDevice (Device release number) low byte
    HIBYTE(0x0050),  // bcdDevice high byte, here v0.2
    1,     // Index of manufacturer  strings
    2,     // Index of product string
    3,     // Index of serial number string
    1      // bNumConfigurations (Number of possible configurations)
};

__ALIGN_BEGIN uint8_t language_descriptor[4] __ALIGN_END =
{
  4,
  3,
  0x09,
  0x04
};

__ALIGN_BEGIN uint8_t configuration_descriptor[127] =
{
  /* Configuration 1 */
  0x09,  /* bLength */
  0x02,  /* bDescriptorType (0x02 = configuration descriptor) */
  LOBYTE(0x007F),/* wTotalLength */
  HIBYTE(0x007F),
  0x02,  /* bNumInterfaces */
  0x01,  /* bConfigurationValue (ID of this configuration) */
  0x00,  /* iConfiguration (unused) */
  0xC0,  /* bmAttributes BUS powered */
  0x32,  /* bMaxPower = 100 mA */
  /* 09 byte */

  /* Standard Interface Association Descriptor */
  0x08,  /* bLength */
  0x0B,  /* bDescriptorType */
  0x00,  /* bFirstInterface */
  0x02,  /* bInterfaceCount */
  0x01,  /* bFunctionClass, 0x01 = Audio */
  0x00,  /* bFunctionSubClass */
  0x20,  /* bFunctionProtocol, AF_VERSION_02_00 Function Protocol code,
            0x20 = 2.0*/
  0x00,  /* iFunction, index of string describing this interface */
  /* 08 byte */

  /********************* Interface 0 ***********************/
  /* Standard Audio Control Interface Descriptor */
  0x09,  /* bLength */
  0x04,  /* bDescriptorType (interface descriptor) */
  0x00,  /* bInterfaceNumber (index of this interface) */
  0x00,  /* bAlternateSetting (index of this setting) */
  0x00,  /* bNumEndpoints (no endpoint, only control endpoint zero) */
  0x01,  /* bInterfaceClass (AUDIO) */
  0x01,  /* bInterfaceSubClass (AUDIO_CONTROL) */
  0x20,  /* bInterfaceProtocol (2.0) */
  0x00,  /* iInterface (unused) */
  /* 09 byte */

  /* Class-Specific AudioControl Interface Descriptor */
  0x09,  /* bLength */
  0x24,  /* bDescriptorType (CS_INTERFACE descriptor) */
  0x01,  /* bDescriptorSubtype (header) */
  LOBYTE(0x0200),  /* bcdADC (release of the Audio Device Class Specification) */
  HIBYTE(0x0200),
  0x03,  /* bCategory, 0x03=Microphone */
  LOBYTE(0x002E),  /* wTotalLength */
  HIBYTE(0x002E),
  0x00,  /* bmControls */
  /* 09 byte */

  /* Clock Source Descriptor */
  0x08,  /* bLength */
  0x24,  /* bDescriptorType, 0x24=CS_INTERFACE */
  0x0A,  /* bDescriptorSubType, 0x0A=CLOCK_SOURCE */
  0x10,  /* bClockID */
  0x01,  /* bmAttributes, 0x01=internal fixed clock */
  0x01,  /* bmControls */
  0x00,  /* bAssocTerminal */
  0x00,  /* iClockSource, index of string describing this clock source */
  /* 08 byte */


  /* Microphone - Input Terminal Descriptor */
  0x11,  /* bLength */
  0x24,  /* bDescriptorType (CS_INTERFACE descriptor) */
  0x02,  /* bDescriptorSubtype (input terminal subtype) */
  0x01,  /* bTerminalID */
  LOBYTE(0x0201),  /* wTerminalType */
  HIBYTE(0x0201),
  0x00,  /* bAssocTerminal (0x00 = no association) */
  0x10,  /* bCSourceID, ClockSourceID */
  NUM_CHANNEL,  /* bNrChannels */
  0x00,  /* bmChannelConfig (spatial locations in the cluster, */
  0x00,  /* 0x00000000=undefined) */
  0x00,
  0x00,
  0x00,  /* iChannelNames (unused) */
  LOBYTE(0x0000),
  HIBYTE(0x0000),
  0x00,  /* iTerminal (unused), index of a string descriptor, describing the
            input terminal */
/* 17 byte */

  /*USB IN: Record output*/
  /* Output Terminal Descriptor */
  0x0C,  /* blength */
  0x24,  /* bDescriptorType (CS_INTERFACE descriptor) */
  0x03,  /* bDescriptorSybtype (output terminal subtype) */
  0x02,  /* bTermialID */
  LOBYTE(0x0101),  /* wTerminalType (usb steaming) */
  HIBYTE(0x0101),
  0x00,  /* bAssocTerminal (unused) */
  0x01,  /* bSource (from input terminal) */
  0x10,  /* bCSource */
  0x00,  /* bmControls */
  0x00,
  0x00,  /* iTerminal (unused) */
/* 12 byte */

  /**************** Interface 1 ******************/
  /* USB record Standard AS Interface Descriptor
   * => Interface 1 / Alternate 0
   * - Audio Streaming Zero Bandwith */
  /* Standard AS Interface Descriptor */
  0x09,  /* bLength */
  0x04,  /* bDescriptorType (interface descriptor) */
  0x01,  /* bInterfaceNumber (index of this interface) */
  0x00,  /* bAlternateSetting (index of this alternate setting) */
  0x00,  /*bNumEndpoints (no endpoint) */
  0x01,  /* bInterfaceClass (AUDIO) */
  0x02,  /* bInterfaceSubClass (AUDIO_STREAMING) */
  0x20,  /* bInterfaceProtocl (unused) */
  0x00,  /* iInterface (unused) */
  /* 09 byte */

  /* USB record Standard AS Interface Descriptors
   * => Interface 1 / Alternate 1
   * - Audio streaming operational */
  /* Standard AS Interface Descriptor */
  0x09,  /* bLength */
  0x04,  /* bDescriptorType (INTERFACE descriptor) */
  0x01,  /* bInterfaceNumber (index of this interface) */
  0x01,  /* bAlternateSetting (index of this alternate setting) */
  0x01,  /* bNumEndpoints (one endpoint) */
  0x01,  /* bInterfaceClass (AUDIO) */
  0x02,  /* bInterfaceSubClass (AUDIO_STREAMING) */
  0x20,  /* bInterfaceProtocol (unused) */
  0x00,  /* iInterface (unused) */
  /* 09 byte */

  /*Class-Specific AS Interface Descriptor */
  0x10,  /* bLength */
  0x24,  /* bDescriptorType (CS_INTERFACE descriptor) */
  0x01,  /* bDescriptorSubType (GENERAL subtype) */
  0x02,  /* bTerminalLink (unit id of the output terminal) */
  0x00,  /* bmControls */
  0x01,  /* bFormatType, 0x01=FORMAT_TYPE_I */
  LOBYTE(0x0001),  /* bmFormats, 0x00000001=PCM */
  HIBYTE(0x0001),
  0x00,
  0x00,
  NUM_CHANNEL,  /* bNrChannels */
  LOBYTE(0x0003),  /* bmChannelConfig TODO: anpassen */
  HIBYTE(0x0003),
  0x00,
  0x00,
  0x00,  /* iChannelNames*/
  /* 16 byte */

  /* USB Audio Type I Format descriptor */
  0x06,  /* bLength */
  0x24,  /* bDescriptorType (CS_INTERFACE descriptor) */
  0x02,  /* bDescriptorSubType (FORMAT_TYPE subtype) */
  0x01,  /* bFormatType, = type 1 format */
  SUBFRAME_SIZE,  /* bSubSlotSize */
  BIT_RESOLUTION,  /* bBitResolution */
  /* 06 byte */

  /* USB record data ep  */
  /* Standard AS Isochronous Audio Data Endpoint Descriptor*/
  0x07,  /* bLength */
  0x05,  /* bDescriptorType (ENDPOINT descriptor) */
  0x81,  /* bEndpointAddress */
  0x05,  /* bmAttributes (isochronous, not shared) */
  LOBYTE(MAX_PACKET_SIZE),  /* wMaxPacketSize, for FULL SPEED must be */
  HIBYTE(MAX_PACKET_SIZE),  /* <= 1023, for HIGH SPEED must be <= 1024 */
#ifdef USE_USB_HS
  0x01,  /* bInterval, 0x04 = 1 packet per 2^(4-1)*125us = 1 packet per ms
            max. bandwidth is accomplished with 0x01 = 1 packet per 125us */
#else
  0x01,  /* bInterval, 0x01 = 1 packet per 2^(1-1)*1ms = 1 packet per ms */
#endif
  /* 07 byte */

  /* Class-Specific AS Isochronous Audio Data Endpoint Descriptor*/
  0x08,  /* bLength */
  0x25,  /* bDescriptorType (CS_ENDPOINT descriptor) */
  0x01,  /* bDescriptorSubType (GENERAL subtype) */
  0x00,  /* bmAttributes */
  0x00,  /* bmControls*/
  0x00,  /* bLockDelayUnits, not used because only for synchronous and adaptive
            endpoints and here an asynchronous endpoint is used*/
  0x00,  /* wLockDelay, see bLockDelayUnits */
  0x00
  /* 08 byte */
};

__ALIGN_BEGIN uint8_t qualifier_descriptor[0x0A] __ALIGN_END =
{
  0x0A, /* bLength */
  0x06, /* bDescriptorType */
  LOBYTE(0x0210), /* bcdUSB */
  HIBYTE(0x0210),
  0xEF, /* bDeviceClass */
  0x02, /* bDeviceSubClass */
  0x01, /* bDeviceProtocol */
  0x40, /* bMaxPacketSize0 */
  0x01, /* bNumConfigurations */
  0x00, /* bReserved */
};
```