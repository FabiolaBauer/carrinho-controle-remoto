# Notas de desenvolvimento

Detalhes técnicos que não cabem no [README](../README.md): decisões de projeto, APIs do ESP-IDF conferidas, ajustes de bancada e o histórico de verificação. A especificação completa está em [ESPECIFICACAO_CODIGO.md](../ESPECIFICACAO_CODIGO.md).

---

## 1. Decisões de projeto

### 1.1 Enlace e protocolo

- **Limite de 300 ms:** a especificação se contradiz. A seção 8.3 diz `link_ok` = `now − last_rx ≤ 300 ms`, mas o teste obrigatório da 9.1 pede "FALHA_COM aos 300 ms e **não** aos 299 ms". Foi seguida a 9.1, que é o lado mais seguro: o enlace cai ao **completar** 300 ms sem pacote válido. Para voltar à leitura da 8.3, troque `<` por `<=` em `link_is_alive()` e ajuste os testes.
- **Controle reiniciado:** quando o enlace cai, o próximo pacote íntegro (origem, tamanho, magic, tipo e CRC corretos) é aceito como "primeiro pacote", qualquer que seja o `seq`. Sair de FALHA_COM continua exigindo o joystick no centro (RF07).
- **Boot sem controle:** `boot_time_ms` é gravado antes de o Wi-Fi subir. Se nenhum pacote chegar em 300 ms, contando o tempo de subida do Wi-Fi, o carrinho entra em FALHA_COM. Tem teste (`test_sm_slow_wifi_boot`).
- **Telemetria:** não é enviada antes do callback do envio anterior. Se o callback não tiver chegado, aquele período é pulado. `rejected_cnt` = rejeições do enlace + rejeições por estado + pacotes perdidos por fila cheia, este último com contador próprio, escrito só pelo callback.
- **Sem callback de envio no controle:** depois de 4 ciclos seguidos pulados (200 ms), a trava é liberada para o controle voltar a enviar. Sem isso, um callback perdido deixaria o carrinho em FALHA_COM para sempre.

### 1.2 Sensor e bateria

- **Sensor:** período fixo de 60 ms com `xTaskDelayUntil`.
- **Sem eco = caminho livre:** se o ECHO sobe mas o eco não volta (nada a menos de uns 4 m), a leitura vale 400 cm. Só é **sensor inválido** quando o ECHO nem sobe (sensor desligado ou fio solto) ou fica preso em nível alto por mais de 5 ciclos (300 ms).
- **Leitura da bateria:** fica no laço de controle (a cada 200 ms, 8 amostras), porque `adc_oneshot_read` não bloqueia (ver seção 3).

### 1.3 Controle

- **LED em INIT:** a especificação não define o padrão. Fica aceso fixo, como PARADO. Na prática o carrinho só manda telemetria depois de sair de INIT.
- **Falha do ADC em operação:** o pacote sai com x = y = 0 (neutro), e o carrinho para. A falha é contada em `adc_falhas=`.
- **Calibração sem leitura:** se nenhuma leitura der certo, o centro fica em 2048 e o erro aparece no log. Se o centro calibrado cair em 0 ou 4095 (joystick desligado), `joystick_normalize()` devolve 0 e o controle manda neutro.

### 1.4 Teste T4

- **Passos 4 e 5:** frente máxima e inversão direta são pacotes **válidos** e não são rejeitados. O T4 verifica a rejeição dos passos 1 a 3 e o comportamento seguro nos passos 4 e 5 (rampa e passagem por zero).
- **Durações:** 3 s de frente máxima e 1 s de ré depois da inversão (`T4_FWD_MS`, `T4_REV_MS`). A "sequência antiga" usa `seq` 10 abaixo do atual (`T4_OLD_SEQ_BACK`).
- No build normal, o código do T4 não existe: o `controller.map` não tem nenhum símbolo `t4_*`.

### 1.5 Ajustes feitos no teste com o hardware (25/11/2026)

- **PWM dos motores de 5 kHz para 20 kHz:** a 5 kHz os motores chiavam (frequência audível) e o ruído atrapalhava o HC-SR04, que só detectava o obstáculo a 4–5 cm. A 20 kHz o chiado sumiu e a detecção voltou para 15 cm. O LEDC do ESP32 aceita 20 kHz com 8 bits de resolução.
- **Zona morta do eixo Y de 10% para 20%:** com 10%, ao soltar o joystick o carrinho parava e, 100 ms depois, voltava a andar sozinho, porque a mola passava do centro. Com 20% ele para e continua parado.

---

## 2. Modo de bancada em detalhe

- **Rádio:** o Wi-Fi e o ESP-NOW não são iniciados, e o `CONTROLLER_MAC` não é exigido. No binário da bancada não há nenhum símbolo `esp_wifi_*`, `esp_now_*` ou `esp_netif_*` (conferido no `build_bench/car.map`). O componente `esp_wifi` ainda é compilado como biblioteca, porque o `PRIV_REQUIRES` não pode depender do Kconfig, mas não é linkado.
- **Mesmo caminho do uso real:** uma tarefa injeta `cmd_packet_t` válidos (20 Hz, `seq` crescente, CRC correto) na **mesma fila** do callback ESP-NOW. Eles passam pela mesma validação, pelo mesmo timeout de enlace, pela máquina de estados, pela mistura, pela rampa e pelos motores.
- **Início em FALHA_COM:** a sequência começa 3 s depois do boot, então o log mostra `EVT link_lost` logo no início. O passo 1 (zero) faz o carrinho voltar a PARADO.

| Passo | Duração | x | y | Esperado |
| --- | --- | --- | --- | --- |
| 1 | 2 s | 0 | 0 | Parado (arma) |
| 2 | 3 s | 0 | +40 | Os dois motores para a frente |
| 3 | 2 s | 0 | 0 | Parada imediata |
| 4 | 3 s | 0 | −40 | Os dois para trás |
| 5 | 2 s | 0 | 0 | Parada imediata |
| 6 | 3 s | +40 | +60 | Esquerdo mais rápido que o direito |
| 7 | 2 s | 0 | 0 | Parada imediata |
| 8 | 3 s | +60 | 0 | Esquerdo para frente, direito para trás |
| 9 | 2 s | 0 | 0 | Parada imediata |

Um anteparo a 15 cm ou menos bloqueia os passos 2 e 6; a ré (passo 4) e o giro (passo 8) continuam liberados.

### 2.1 Ajuste de `PWM_MIN_PCT`

Um comando de 1 a 100% vira PWM de `PWM_MIN_PCT` a `MAX_PWM_PCT`; 0 continua 0. O padrão é 60.

1. Use o modo de bancada com as rodas fora do chão.
2. Baixe `PWM_MIN_PCT` no `config.h` (por exemplo, 20) e recompile.
3. No passo 2 (y = +40), as rodas devem girar logo no começo da rampa, sem zumbido parado.
4. Ache o menor valor em que **as duas** rodas começam a girar e some uns 5 pontos de margem.
5. Repita com o carrinho no chão, porque o atrito é maior.

Para limitar a velocidade máxima, use `MAX_PWM_PCT`: 100% do joystick vira exatamente `MAX_PWM_PCT`.

---

## 3. APIs do ESP-IDF v6.1 conferidas (RNF05)

A validação foi feita nos headers e fontes do ESP-IDF v6.1 instalado, que são a origem da documentação oficial. A ordem de inicialização foi conferida no exemplo oficial `examples/wifi/espnow`.

| API | Assinatura / fato confirmado | Fonte (em `components/`) |
| --- | --- | --- |
| `esp_now_init` | `esp_err_t esp_now_init(void)` | `esp_wifi/include/esp_now.h` |
| `esp_now_register_recv_cb` | `void (*)(const esp_now_recv_info_t *esp_now_info, const uint8_t *data, int data_len)` | `esp_wifi/include/esp_now.h` |
| `esp_now_register_send_cb` | `void (*)(const esp_now_send_info_t *tx_info, esp_now_send_status_t status)` | `esp_wifi/include/esp_now.h` |
| `esp_now_send` | `esp_err_t (const uint8_t *peer_addr, const uint8_t *data, size_t len)` | `esp_wifi/include/esp_now.h` |
| `esp_now_add_peer` | `esp_err_t (const esp_now_peer_info_t *peer)` | `esp_wifi/include/esp_now.h` |
| Ordem de inicialização | `nvs_flash_init` → `esp_netif_init` → `esp_event_loop_create_default` → `esp_wifi_init` → `esp_wifi_set_storage(RAM)` → `esp_wifi_set_mode` → `esp_wifi_start` → `esp_wifi_set_channel` → `esp_now_init` | `examples/wifi/espnow` |
| `ledc_timer_config_t` / `ledc_channel_config_t` | `intr_type` está `deprecated` e não é usado | `esp_driver_ledc/include/driver/ledc.h` |
| `ledc_set_duty`, `ledc_update_duty` | Não são thread-safe: só o laço de controle chama | `esp_driver_ledc/include/driver/ledc.h` |
| `gpio_install_isr_service`, `gpio_isr_handler_add` | Interrupção do ECHO | `esp_driver_gpio/include/driver/gpio.h` |
| `adc_oneshot_*` | `adc_oneshot_read` não bloqueia: usa `adc_lock_try_acquire` e retorna `ESP_ERR_TIMEOUT` se o ADC estiver ocupado | `esp_adc/adc_oneshot.c` |
| `adc_cali_create_scheme_line_fitting` | Suportado no esp32 | `esp_adc/include/esp_adc/adc_cali_scheme.h` |
| `esp_timer_create`, `esp_timer_start_periodic` | Campo `skip_unhandled_events`, despacho `ESP_TIMER_TASK` | `esp_timer/include/esp_timer.h` |
| `xTaskDelayUntil` | Substitui `vTaskDelayUntil`, removido no v6 | `freertos/.../task.h` |
| `ADC_ATTEN_DB_12`, `ADC_BITWIDTH_DEFAULT` | 12 bits no ESP32 | `hal/adc_types.h`, `soc/esp32/include/soc/soc_caps.h` |
| `Kconfig.projbuild` + `SDKCONFIG_DEFAULTS` com `;` | `CONFIG_CAR_BENCH_MODE=y` e `CONFIG_FW_TEST_T4=y` aparecem nos `sdkconfig` gerados | Build local |

---

## 4. Testes unitários: observações

- O alvo `linux` do ESP-IDF **não funciona no Windows** (`idf.py --preview set-target linux` falha com `ld.lld: error: unable to find library -ladvapi32`). Por isso os testes são compilados de forma nativa com `gcc` (MinGW) e o Unity que vem no IDF; o `test_main.c` tem `main()` próprio fora do ESP32.
- O build de `test_apps/logic_host` para `esp32` compila sem warnings, mas não foi executado numa placa.
- Os testes pegam o bug de reinício do controle: com a versão antiga do `link.c`, `test_link_controller_restart` e `test_sm_controller_restart` falham.

---

## 5. Histórico de verificação

| Data | Verificação |
| --- | --- |
| 15/11/2026 | Carrinho compila sem warnings (modo normal e bancada); 19/19 testes |
| 16/11/2026 | Controle compila sem warnings (normal e T4); 21/21 testes |
| 25/11/2026 | Primeiro teste funcional no hardware (ver README, seção "Resultados") |
| 27/11/2026 | 22/22 testes, gcc 16.1.0 (MinGW-W64) |
