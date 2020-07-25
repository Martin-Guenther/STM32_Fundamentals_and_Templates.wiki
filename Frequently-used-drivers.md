## UART
A global UART handle must be instantiated and UART must be initialized before it can be used.
```
UART_HandleTypeDef huart1;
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