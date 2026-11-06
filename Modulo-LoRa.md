# Módulo de Memória Flash

O módulo de memória Flash gerencia a memória externa usada para persistir
pacotes de dados do voo. A interface pública está declarada em
[`include/avionics/flash_memory.h`](../include/avionics/flash_memory.h) e a
implementação está em
[`src/avionics/flash_memory.c`](../src/avionics/flash_memory.c).

## Hardware e comunicação

A memória externa é acessada pelo driver `esp_flash` sobre o barramento SPI.
As configurações usadas pelo módulo são:

| Parâmetro | Valor |
|---|---:|
| Host SPI | `SPI2_HOST` |
| MOSI | GPIO 23 |
| MISO | GPIO 19 |
| SCLK | GPIO 18 |
| Chip select | GPIO 5 |
| Frequência do dispositivo | 40 MHz |
| Modo de operação | `SPI_FLASH_FASTRD` |
| Transferência máxima configurada | 4096 bytes |

Os pinos são definidos em
[`include/configs/pins.h`](../include/configs/pins.h), e o host SPI é definido
em [`include/configs/launch_settings.h`](../include/configs/launch_settings.h).

## Estrutura armazenada

Cada pacote persistido é uma instância de `data_package`, definida em
[`include/configs/launch_settings.h`](../include/configs/launch_settings.h).
Essa estrutura tem 64 bytes e contém timestamp, posição, altitudes,
acelerações, velocidades angulares e status do sistema.

O módulo usa o marcador de 32 bits `0x4E424C47` para identificar o início de
um registro de voo. A organização lógica da memória é:

```text
marcador de log (4 bytes)
pacote de voo (64 bytes)
pacote de voo (64 bytes)
...
marcador de log (4 bytes)
pacote de voo (64 bytes)
...
```

Ao inicializar, o módulo percorre a memória a partir do endereço zero. Um
marcador de log avança 4 bytes; qualquer outro conteúdo é tratado como um
pacote de 64 bytes. O primeiro marcador com valor `0xFFFFFFFF` é considerado
o próximo endereço livre. Esse mecanismo permite continuar a gravação após um
reinício sem apagar registros anteriores.

## Inicialização

`flash_memory_init()` cria o estado do módulo e executa:

1. alocação da estrutura de controle;
2. inicialização do barramento SPI;
3. adição da memória Flash ao barramento;
4. inicialização do dispositivo `esp_flash`;
5. leitura do ID do chip;
6. leitura da capacidade física;
7. busca do próximo endereço livre;
8. gravação de um marcador de log;
9. confirmação do estado inicializado.

Exemplo:

```c
flash_memory_t *flash = flash_memory_init();
if (!flash_memory_is_initialized(flash)) {
    // Tratar falha de inicialização.
}
```

Em caso de falha de alocação, configuração, inicialização, leitura do ID,
leitura da capacidade ou varredura da memória, a função retorna `NULL` ou
deixa o módulo não inicializado e registra um erro.

`flash_memory_is_initialized()` também trata um ponteiro `NULL` como não
inicializado.

## API pública

### `flash_memory_t *flash_memory_init(void)`

Inicializa o dispositivo externo e retorna um handle opaco
`flash_memory_t *`. O handle deve ser validado antes de ser usado.

### `bool flash_memory_is_initialized(const flash_memory_t *flash_memory)`

Retorna `true` apenas quando o handle é válido e a inicialização foi concluída
com sucesso.

### `void flash_memory_save_flight_package(...)`

Grava um `data_package` no próximo endereço livre. A função usa a rotina
interna de escrita e avança o ponteiro após uma gravação bem-sucedida.
Chamadas com memória não inicializada, sem espaço ou com falha do driver são
registradas e não produzem uma gravação válida.

```c
data_package package = {
    .timestamp_ms = timestamp,
    .altitude_1 = altitude,
    .flight_stage = stage,
};

flash_memory_save_flight_package(flash, package);
```

### `void flash_memory_read_flight_data(flash_memory_t *flash_memory)`

Percorre os registros gravados desde o endereço zero e imprime os dados no
console usando o módulo de logs. Para cada log, imprime um cabeçalho CSV com
timestamp, latitude, longitude, altitudes, acelerações, giroscópios, estágio
de voo, satélites, tensão da bateria e CRC.

O timestamp é exibido em segundos, a latitude e a longitude permanecem nas
unidades escaladas de `data_package`, e a tensão da bateria é convertida de
décimos de volt para volts. A função detecta marcadores ou pacotes
incompletos e interrompe a leitura com uma mensagem de erro.

### `void flash_memory_reset(flash_memory_t *flash_memory)`

Apaga o chip inteiro com `esp_flash_erase_chip()`, define o endereço livre
como zero e grava um novo marcador de log. Essa operação remove todos os
pacotes persistidos e deve ser usada apenas quando os dados puderem ser
descartados.

## Rotinas internas de leitura e escrita

O arquivo de implementação também contém `flash_memory_write()` e
`flash_memory_read()`. Elas não fazem parte da API declarada no header:

- `flash_memory_write()` valida o handle, os dados, o tamanho e o espaço
  disponível antes de chamar `esp_flash_write()`;
- `flash_memory_read()` lê a partir do endereço zero para um buffer fornecido,
  validando o tamanho e o destino antes de chamar `esp_flash_read()`.

Como não estão declaradas no header, essas rotinas devem ser tratadas como
detalhes internos e não devem ser chamadas por outros módulos.

## Tratamento de falhas e operação

As falhas são registradas com a tag `FLASH_MEMORY` e o código retornado pelo
ESP-IDF. O módulo não retorna `esp_err_t` nas operações públicas de gravação,
leitura e reset; por isso, o chamador deve observar os logs e validar o estado
do handle.

Antes de usar a memória:

1. confirme a alimentação, GND e a conexão SPI;
2. verifique MOSI, MISO, SCLK e CS conforme a pinagem;
3. inicialize o módulo uma única vez;
4. valide `flash_memory_is_initialized()`;
5. evite chamar `flash_memory_reset()` em dados que ainda precisam ser
   preservados;
6. acompanhe os logs de espaço insuficiente e falhas de leitura ou escrita.

O módulo sinaliza memória cheia quando não encontra espaço para outro
marcador ou pacote. Não há política de sobrescrita circular ou compactação
automática.

## Arquivos relacionados

- [`include/avionics/flash_memory.h`](../include/avionics/flash_memory.h):
  declarações da API pública.
- [`src/avionics/flash_memory.c`](../src/avionics/flash_memory.c): driver SPI,
  busca de espaço, leitura, gravação e reset.
- [`include/configs/launch_settings.h`](../include/configs/launch_settings.h):
  configuração SPI e estrutura `data_package`.
- [`include/configs/pins.h`](../include/configs/pins.h): pinagem do barramento
  SPI e do chip select.
