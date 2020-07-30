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
  
### Audio Device Class