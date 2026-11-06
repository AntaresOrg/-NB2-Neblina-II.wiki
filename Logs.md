# Módulo de Logs

O módulo de logs fornece uma interface única para mensagens de diagnóstico,
operação e acompanhamento do firmware. A interface pública está declarada em
[`include/utils/logs.h`](../include/utils/logs.h) e a implementação está em
[`src/utils/logs.c`](../src/utils/logs.c).

## Formato das mensagens

Cada mensagem é escrita no console serial no seguinte formato:

```text
<tempo em ms> | [<nível>] [<tag>]: <mensagem>
```

Exemplo:

```text
    125 ms | [INFO] [I2C]: I2C initialized successfully
```

O tempo é obtido por `esp_timer_get_time()` e convertido de microssegundos
para milissegundos. A mensagem sempre termina com uma quebra de linha.

Quando a tag é `NULL`, o prefixo da tag é omitido:

```text
    125 ms | [INFO]: mensagem sem tag
```

As cores ANSI são aplicadas pelo módulo conforme o nível. Para visualizá-las
corretamente, use um monitor serial compatível com cores. O projeto habilita
essa saída no `platformio.ini` com `CONFIG_LOG_COLORS=1`.

## Níveis de log

| Enum | Macro | Cor | Uso recomendado |
|---|---|---|---|
| `LOG_LEVEL_DEBUG` | `LOGD` | Azul | Detalhes para depuração |
| `LOG_LEVEL_WARNING` | `LOGW` | Amarelo | Situações anormais que não interrompem o fluxo |
| `LOG_LEVEL_ERROR` | `LOGE` | Vermelho | Falhas que exigem tratamento ou investigação |
| `LOG_LEVEL_INFO` | `LOGI` | Verde | Eventos normais e informações operacionais |

Os valores do enum são `DEBUG = 0`, `WARNING = 1`, `ERROR = 2` e `INFO = 3`.
O módulo não filtra mensagens por nível: todas as mensagens recebidas por
`log_write()` são enviadas ao console.

## API pública

### `void log_write(const char *tag, log_level_t level, const char *fmt, ...)`

Escreve uma mensagem formatada usando uma tag, um nível e uma string de
formatação compatível com `printf`:

```c
log_write("SENSOR", LOG_LEVEL_INFO, "Pressao: %.2f Pa", pressure);
```

O argumento `fmt` deve ser uma string de formato válida para os argumentos
variádicos fornecidos. A função usa `va_list`, `va_start`, `vprintf` e
`va_end` para formatar a mensagem.

### Macros `LOGD`, `LOGW`, `LOGE` e `LOGI`

As macros são a forma recomendada de registrar mensagens, pois evitam repetir
o enum do nível:

```c
#define LOG_TAG "BMP280"

LOGI(LOG_TAG, "Sensor inicializado");
LOGW(LOG_TAG, "Leitura fora da faixa: %.2f", value);
LOGE(LOG_TAG, "Falha ao ler o registrador: %s", esp_err_to_name(error));
LOGD(LOG_TAG, "Amostra recebida: %u", sample_count);
```

Internamente, cada macro chama `log_write()` com o nível correspondente.

## Boas práticas

- Use tags curtas e estáveis, normalmente derivadas do nome do módulo.
- Use `LOGI` para eventos importantes do ciclo de vida e resultados de testes.
- Use `LOGW` para condições recuperáveis ou inesperadas.
- Use `LOGE` junto com o código e a descrição do erro quando uma operação
  falhar.
- Use `LOGD` para dados de investigação que possam gerar muitas mensagens.
- Mantenha os especificadores de formato compatíveis com os tipos enviados.

O módulo escreve diretamente no `stdout` por meio de `printf()` e `vprintf()`;
portanto, não persiste mensagens na memória Flash nem fornece uma API de
leitura posterior.

## Arquivos relacionados

- [`include/utils/logs.h`](../include/utils/logs.h): enum, função e macros da
  API pública.
- [`src/utils/logs.c`](../src/utils/logs.c): formatação, timestamp, cores e
  saída serial.
- [`platformio.ini`](../platformio.ini): habilitação das cores do monitor
  serial.
