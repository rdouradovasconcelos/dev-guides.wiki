
O RA6T2 (Cortex-M33) possui DWT para contagem de ciclos da CPU

Para habilitar o DWT: 
```c
// Ativar DWT
coreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
DWT->CYCCNT = 0;
DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
```

Para medição dos ciclos:

```c
static inline uint32_t get_cycles(void){
  return DWT->CYCCNT;
}
```

Para realizar o teste e contagem de ciclos de uma laço específico, meça os ciclos antes e depois calcule a média por iteração. 

```c


```

2. Alternativa com GPT, se quiser medir em microssegundos. 
- Configurar o GPT com clock conhecido (ex.: PCLKD = 120 MHz)
- Usar R_GPT_Open, R_GPT_Start, Leia R_GPT_CouterGet( ) antes/depois do laço que deseja medir


observação: Desabilitar interrupções durante a medição, salvar os dados via RTT ou UART para análise. 


3. Análise

- Compara os ciclos médios e converta para tempo

```c
tempo_us = (avg_cycles / CPU_FREQ_HZ) * 1e6
```
Ex.: CPU = 120 MHz -> 120 ciclos ~= 1us

