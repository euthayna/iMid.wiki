Para esse projeto usaremos o módulo ESP32, um sensor LDR e um sensor de temperatura DS18B20.

### ESP32

A ESP32 é uma série de microcontroladores de baixo custo e baixo consumo de energia. Também é um sistema-em-um-chip com microcontrolador integrado.

**Processador:** _Xtensa® Dual-Core 32-bit LX6_

**Memória Flash programável:** _4 MB_

**Memória RAM:** _520 KBytes_

**Memória ROM:** _448 KBytes_

**Clock máximo:** _240 MHz_

**Pinos Digitais GPIO:** _11 (todos com PWM)_

**Resolução do PWM:** _até 16 bits (ajustável via código)_

**Wireless:** _802.11 b/g/n - 2.4GHz (antena integrada)_

**Modos de operação:** _Access Point / Estação / Access Point + Estação_

**Bluetooth:** _Low Energy padrão 4.2 integrado_

**Tensão de alimentação externa:** 4,5 V a 9 V (o módulo possui regulador integrado para 3,3 V)

imagem ESP32

### DS18B20

O sensor de temperatura DS18B20 é um termômetro digital produzido pela Dallas Instruments.

Em geral, sensores de temperaturas são analógicos (entenda Grandezas digitais e analógicas) e fornecem um valor de tensão ou corrente que será interpretado pelo microcontrolador.

Já o sensor DS18B20 possui sua própria inteligência. Ele é capaz de ler a temperatura, interpreta-la e enviar a informação do valor de temperatura em graus Celsius para o microcontrolador usando um barramento de apenas um fio (protocolo de comunicação One wire ou 1-wire ).

O sensor de temperatura DS18B20 pode medir temperaturas entre -55 ºC e 125 ºC com uma precisão de cerca de 0,5 ºC na faixa de -10 ºC e +85 ºC.

IMAGEM DS18B20

### LDR
LDR, ou Resistor Dependente de Luz, é, basicamente, um resistor que varia sua resistência conforme a intensidade de luz que incide sobre ele. Os tipos mais comuns possuem maior sensibilidade à luz visível. Porém, existem variações que permitem maior sensibilidade à luz infravermelha. Ele possui apenas duas pernas e não tem polaridade.
 
Uma informação importante, é que o LDR pode apresentar certos atrasos para variar a resistência. Podendo demorar cerca de 10ms para detectar a mudança de um ambiente escuro para um claro, mas para nosso projeto esse atraso é irrelevante.

IMAGEM LDR

### Neste projeto

IMAGEM DA protoboard com a ESP
***
[Anterior]() |
[Próxima]()