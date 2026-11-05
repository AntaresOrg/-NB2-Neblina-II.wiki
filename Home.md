# Neblina II (NB2) — Wiki da Aviônica

Bem-vindo à Wiki oficial do repositório do **Neblina II (NB2)** da **Antares Foguetemodelismo**! Este espaço centraliza a documentação técnica do firmware, esquemáticos e arquitetura desenvolvidos para o foguete de combustível sólido com apogeu alvo de **3 km**.

## Visão Geral do Projeto

O sistema de aviônica do Neblina II é responsável por:
* Aquisição de dados de voo (atitude, altitude, aceleração e posição GPS).
* Armazenamento de telemetria em alta taxa de amostragem na memória NOR Flash.
* Transmissão de dados em tempo real via radiofrequência (LoRa) para a Ground Station.
* Gerenciamento da sequência de recuperação e acionamento das cargas de ejeção.

| Parâmetro | Especificação Técnica |
| :--- | :--- |
| **Apogeu Alvo** | 3.000 m (3 km) |
| **Propulsão** | Motor a combustível sólido |
| **Microcontrolador** | ESP32 |
| **Framework** | ESP-IDF / PlatformIO |
| **Altimetro** | BMP280 |
| **Acelerômetro** | MPU6050 |
| **GPS** | NEO N9M |
| **Memória Flash** | W25Q128 |
| **Telemetria RF** | Transceptor LoRa |
| **Linguagem** | C |

---

## Visão geral e arquitetura

* **[Visão Geral do Projeto](Visao-Geral-do-Projeto)**  
  Apresenta a arquitetura do firmware, o fluxo de inicialização no ESP32, a organização entre `include/` e `src/` e a integração entre aviônica, telemetria, armazenamento e rotina de voo.
* **[Rotina de Voo (`flight_routine.c`)](Rotina-de-Voo)**  
  Documenta o fluxo da missão, os estágios de voo e a coordenação das decisões baseadas nos dados dos sensores.
* **[Entrada da Aplicação (`main.c`)](Entrada-da-Aplicacao)**  
  Descreve o ponto de entrada `app_main`, a inicialização dos subsistemas e os testes de integração executados no firmware.

## Aviônica e sensores

* **[Barômetro BMP280 (`bmp280.h`)](Modulo-BMP280)**  
  Documentação da leitura de pressão e temperatura, verificação de inicialização e cálculo das altitudes relativa e absoluta.
* **[Unidade Inercial MPU6050 (`mpu6050.h`)](Modulo-MPU6050)**  
  Documentação das leituras de aceleração e velocidade angular nos três eixos, além do estado de inicialização da IMU.
* **[Interface I2C (`i2c.h`)](Modulo-I2C)**  
  Documentação da configuração compartilhada do barramento I2C, leitura e escrita de registradores e conversão de valores de 16 bits.

## Telemetria e comunicação

* **[Módulo LoRa (`lora.h`)](Modulo-LoRa)**  
  Documentação da comunicação com o transceptor E22-900M30S, incluindo inicialização, disponibilidade, frequência, largura de banda e envio de pacotes.
* **[GPS/GNSS NEO-M9N (`gps.h`)](Modulo-GPS)**  
  Documentação da aquisição de satélites, latitude, longitude e altitude para monitoramento e telemetria do voo.

## Armazenamento e dados

* **[Memória Flash (`flash_memory.h`)](Modulo-Flash-Memory)**  
  Documentação do armazenamento não volátil de pacotes de voo, incluindo inicialização, verificação de estado, reset, gravação e leitura dos dados.
* **[Pacote de Dados de Voo (`launch_settings.h`)](Pacote-de-Dados-de-Voo)**  
  Especifica a estrutura `data_package`, seus 64 bytes, timestamp, posição, altitudes, acelerações, velocidades angulares e status do sistema.

## Utilitários e configuração

* **[Sistema de Logs (`logs.h`)](Modulo-de-Logs)**  
  Documentação dos níveis `DEBUG`, `WARNING`, `ERROR` e `INFO`, da função `log_write` e dos macros `LOGD`, `LOGW`, `LOGE` e `LOGI`.
* **[Pinagem do Hardware (`pins.h`)](Configuracao-de-Pinos)**  
  Reúne o mapeamento dos pinos I2C e SPI do ESP32, incluindo SCL, SDA, MISO, MOSI, clock e chip select da memória Flash.
* **[Configuração do Firmware (`platformio.ini`)](Configuracao-do-Firmware)**  
  Descreve a placa ESP32, o framework ESP-IDF, a velocidade do monitor serial e as flags de compilação do projeto.

## Desenvolvimento e operação

* **[Compilação e Upload](Compilacao-e-Upload)**  
  Guia para configurar o ambiente PlatformIO, compilar o firmware, fazer o upload para a placa e acompanhar o monitor serial.
* **[Formato da Telemetria](Formato-da-Telemetria)**  
  Documenta a representação dos campos do pacote de voo, unidades, escalas e informações necessárias para interpretação no solo.
* **[Testes de Bancada](Testes-de-Bancada)**  
  Descreve os testes locais dos periféricos e os cuidados para validar sensores, memória Flash e comunicação antes do lançamento.
