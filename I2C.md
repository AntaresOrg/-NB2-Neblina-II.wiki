# Módulo I2C

O módulo I2C centraliza a configuração e as operações de comunicação do
barramento I2C compartilhado pelos sensores da aviônica do Neblina II. A
interface pública está declarada em
[`include/utils/i2c.h`](../include/utils/i2c.h) e a implementação está em
[`src/utils/i2c.c`](../src/utils/i2c.c).

## Responsabilidades

O módulo:

- configura o ESP32 como mestre I2C;
- instala o driver I2C do ESP-IDF uma única vez;
- fornece leitura e escrita de registradores de dispositivos;
- aplica um timeout de 100 ms às transações;
- registra falhas com o código retornado pelo ESP-IDF;
- converte sequências de dois bytes para inteiros de 16 bits.

Sensores como o BMP280 e o MPU6050 podem compartilhar o mesmo barramento,
desde que possuam endereços I2C distintos.

## Configuração do barramento

| Parâmetro | Valor |
|---|---:|
| Controlador | `I2C_NUM_0` |
| Modo | Mestre |
| SDA | GPIO 21 |
| SCL | GPIO 22 |
| Frequência | 100 kHz |
| Pull-up do SDA | Habilitado pelo driver |
| Pull-up do SCL | Habilitado pelo driver |
| Timeout por transação | 100 ms |

Os pinos são definidos em
[`include/configs/pins.h`](../include/configs/pins.h), enquanto o controlador e
a frequência ficam em
[`include/configs/launch_settings.h`](../include/configs/launch_settings.h).
As linhas SDA e SCL devem estar eletricamente compartilhadas entre os
dispositivos e precisam de resistores de pull-up adequados ao hardware. Os
pull-ups configurados no driver não substituem a verificação do circuito
montado.

## Inicialização

`initialize_i2c()` deve ser chamada antes de qualquer operação de leitura ou
escrita:

```c
#include "utils/i2c.h"

if (!initialize_i2c()) {
    // Interromper a inicialização do sensor ou tratar a falha.
}
```

Durante a inicialização, a função:

1. evita reinstalar o driver caso o barramento já esteja inicializado;
2. configura modo, pinos, pull-ups e frequência;
3. chama `i2c_param_config()`;
4. instala o driver com `i2c_driver_install()`;
5. atualiza o estado interno somente após as duas operações terem sucesso.

`i2c_is_initialized()` retorna o estado interno de inicialização. Esse estado é
mantido pelo módulo e não substitui a validação de disponibilidade de um
dispositivo específico no barramento.

## API pública

### `bool initialize_i2c(void)`

Configura e instala o barramento I2C. Retorna `true` em caso de sucesso. Uma
chamada repetida também retorna `true`, registrando um aviso de que o
barramento já foi inicializado.

### `bool i2c_is_initialized(void)`

Retorna `true` depois de uma inicialização bem-sucedida e `false` antes disso.

### `esp_err_t read_register(...)`

Lê `length` bytes a partir de um registrador:

```c
uint8_t data[2];
esp_err_t error = read_register(
    I2C_MASTER_NUM,
    0x76,
    0xF7,
    data,
    sizeof(data)
);
```

A operação usa `i2c_master_write_read_device()`: primeiro envia o endereço do
registrador (`reg`) e, em seguida, lê os bytes para `data`. O endereço deve
ser informado no formato de endereço I2C de 7 bits usado pelo ESP-IDF, como
`0x76` ou `0x77` para as variantes do BMP280.

O retorno é um `esp_err_t`. `ESP_OK` indica sucesso; qualquer outro valor
indica falha e é registrado com porta, endereço, registrador, tamanho da
leitura e descrição do erro.

### `esp_err_t write_register(...)`

Escreve um byte em um registrador:

```c
esp_err_t error = write_register(
    I2C_MASTER_NUM,
    0x68,
    0x6B,
    0x00
);
```

A função envia uma sequência de dois bytes, `{reg, value}`, usando
`i2c_master_write_to_device()`. O retorno e o tratamento de erros seguem a
mesma convenção de `read_register()`.

### `uint16_t read_u16(const uint8_t *data)`

Combina dois bytes em um inteiro sem sinal no formato little-endian:

```text
resultado = data[0] | (data[1] << 8)
```

`data` deve apontar para pelo menos dois bytes válidos.

### `int16_t read_i16(const uint8_t *data)`

Combina dois bytes em um inteiro com sinal no formato little-endian. É útil
para valores de sensores representados em complemento de dois. Assim como em
`read_u16()`, o ponteiro deve apontar para pelo menos dois bytes válidos.

## Fluxo recomendado para um sensor

1. Inicializar o barramento uma vez durante a inicialização do firmware.
2. Confirmar o endereço I2C específico do sensor.
3. Escrever os registradores de configuração com `write_register()`.
4. Ler os registradores de dados com `read_register()`.
5. Interpretar os bytes usando a ordem e a escala definidas pelo datasheet do
   sensor.
6. Verificar sempre o `esp_err_t` antes de usar os dados recebidos.

O módulo I2C não interpreta unidades físicas, calibração ou escalas dos
sensores. Essa responsabilidade pertence ao driver de cada dispositivo.

## Tratamento de falhas

Falhas de configuração são registradas durante `initialize_i2c()` e fazem a
função retornar `false`. Falhas de transação são registradas por
`read_register()` e `write_register()` e retornadas ao chamador como
`esp_err_t`.

Os erros mais comuns durante testes de bancada são:

- endereço I2C incorreto;
- SDA e SCL invertidos ou conectados aos GPIOs errados;
- ausência de referência comum de GND;
- pull-up inadequado;
- dispositivo sem alimentação;
- conflito de endereços entre dois dispositivos;
- registrador ou sequência de inicialização incorretos.

## Arquivos relacionados

- [`include/utils/i2c.h`](../include/utils/i2c.h): declarações da API pública.
- [`src/utils/i2c.c`](../src/utils/i2c.c): configuração e transações do
  barramento.
- [`include/configs/pins.h`](../include/configs/pins.h): mapeamento dos GPIOs.
- [`include/configs/launch_settings.h`](../include/configs/launch_settings.h):
  controlador e frequência.
- [`include/avionics/bmp280.h`](../include/avionics/bmp280.h): interface do
  barômetro que utiliza I2C.
- [`include/avionics/mpu6050.h`](../include/avionics/mpu6050.h): interface da
  unidade inercial que utiliza I2C.
