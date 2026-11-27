# Carrinho controlado por joystick com ESP32

Carrinho de tração diferencial controlado remotamente por um joystick, com **dois ESP32** que se comunicam por **ESP-NOW**. O carrinho para sozinho diante de obstáculos, ao perder o sinal do controle e ao soltar o joystick, e só volta a andar depois que o joystick passa pelo centro.

Trabalho da disciplina de **Sistemas Embarcados** (Grau B), Unisinos.

![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v6.1-red) ![Linguagem](https://img.shields.io/badge/linguagem-C-blue) ![Alvo](https://img.shields.io/badge/alvo-ESP32-black) ![Testes](https://img.shields.io/badge/testes%20unit%C3%A1rios-22%2F22-brightgreen)

---

## Sumário

- [Visão geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Hardware](#hardware)
- [Arquitetura do software](#arquitetura-do-software)
- [Máquina de estados do carrinho](#máquina-de-estados-do-carrinho)
- [Protocolo de comunicação](#protocolo-de-comunicação)
- [Parâmetros principais](#parâmetros-principais)
- [Como compilar e gravar](#como-compilar-e-gravar)
- [Modos de teste](#modos-de-teste)
- [Testes](#testes)
- [Resultados](#resultados)
- [Problemas encontrados e soluções](#problemas-encontrados-e-soluções)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Documentação](#documentação)

---

## Visão geral

```mermaid
flowchart LR
    subgraph C["Controle (ESP32 #1)"]
        J["Joystick<br/>X, Y, botão"] --> ADC["ADC1 + calibração<br/>zona morta"]
        ADC --> TX["Pacote + CRC-8<br/>a cada 50 ms"]
        UI["LED de estado"]
    end
    subgraph K["Carrinho (ESP32 #2)"]
        RX["Validação do pacote"] --> SM["Máquina de estados"]
        SON["HC-SR04"] --> SM
        SM --> MIX["Mistura + rampa"]
        MIX --> HB["Ponte H<br/>2 motores DC"]
        SM --> BZ["Buzina / LEDs"]
        TEL["Telemetria"]
    end
    TX -- "ESP-NOW 20 Hz" --> RX
    TEL -- "ESP-NOW 5 Hz" --> UI
```

- O **controle** lê o joystick e envia um comando a cada 50 ms (20 Hz), mesmo com o joystick parado: esse envio contínuo é o "sinal de vida" do enlace.
- O **carrinho** valida cada pacote, decide o que fazer numa máquina de estados que roda a cada 10 ms e aciona os motores. A cada 200 ms devolve uma telemetria (estado, distância, bateria e comandos rejeitados), que o controle mostra no LED.

---

## Funcionalidades

| Função | Como funciona |
| --- | --- |
| **Direção** | Eixo Y: frente e ré. Eixo X: giro. O carrinho mistura os eixos (`esquerdo = y + x`, `direito = y − x`). |
| **Parada ao soltar** | Joystick no centro para os motores na hora, com freio ativo. |
| **Obstáculo** | A 15 cm ou menos, bloqueia o avanço. Ré e giro continuam liberados para sair. Libera acima de 20 cm (histerese). |
| **Sensor com defeito** | Sem resposta do sensor por 3 leituras, trata como obstáculo (falha segura). |
| **Perda de sinal** | 300 ms sem pacote válido: para e entra em falha de comunicação. |
| **Retomada segura** | Depois de ligar ou de uma falha, só volta a andar com o joystick passando pelo centro. Nunca sai andando sozinho. |
| **Pacotes inválidos** | Rejeita pacotes de outro MAC, com CRC errado, sequência antiga ou valor fora de faixa. |
| **Aceleração suave** | Rampa de 0 a 100% em 0,5 s; parada imediata. Ao inverter o sentido, passa por zero e espera 50 ms. |
| **Buzina** | O botão do joystick toca o buzzer do carrinho. |
| **LED de estado** | O LED do controle mostra o estado do carrinho (tabela abaixo). |

| LED do controle | Estado do carrinho |
| --- | --- |
| Aceso fixo | PARADO |
| Pisca a 1 Hz | OPERANDO |
| Pisca a 4 Hz | OBSTACULO |
| Duas piscadas curtas por segundo | FALHA_COM |
| Apagado | Sem telemetria (carrinho desligado ou fora de alcance) |

---

## Hardware

### Componentes

- 2 placas ESP32 (DevKit)
- 1 módulo joystick analógico (2 eixos + botão)
- 1 ponte H L298N (ou TB6612, com o mesmo mapa de pinos)
- 2 motores DC com rodas (tração diferencial)
- 1 sensor ultrassônico HC-SR04
- 1 buzzer e LEDs de sinalização
- Bateria para os motores e regulador step-down de 5 V para a eletrônica

### Ligações do carrinho

| Função | GPIO | Observação |
| --- | --- | --- |
| Motor esquerdo: ENA (PWM) / IN1 / IN2 | 25 / 26 / 27 | Retirar o jumper de ENA do L298N |
| Motor direito: ENB (PWM) / IN3 / IN4 | 13 / 32 / 33 | Retirar o jumper de ENB do L298N |
| HC-SR04 TRIG | 4 | |
| HC-SR04 ECHO | 18 | **O eco é 5 V: usar divisor resistivo** para 3,3 V |
| Tensão da bateria | 34 | ADC1, via divisor resistivo |
| Buzzer | 19 | Tom de 2 kHz por PWM |
| LEDs de movimento | 21 | Acesos enquanto algum motor gira (220 Ω por LED) |
| DEBUG (analisador lógico) | 23 | Muda de nível quando os motores chegam a zero |

### Ligações do controle

| Pino do joystick | Liga em | Observação |
| --- | --- | --- |
| VRx (eixo X) | GPIO 34 | ADC1 |
| VRy (eixo Y) | GPIO 35 | ADC1 |
| VCC | **3V3** | Não ligar em 5 V: o ADC do ESP32 aceita no máximo 3,3 V |
| GND | GND | |
| SW (botão) | GPIO 32 | Pull-up interno |
| LED de estado | GPIO 2 | LED da própria placa |

Só o **ADC1** é usado, porque o ADC2 é compartilhado com o Wi-Fi.

### Alimentação

- Ponte H e motores direto na bateria; ESP32 e HC-SR04 num trilho de 5 V por step-down.
- **GND comum** entre todos os circuitos e capacitores de desacoplamento.
- Recomendado: resistores de 10 kΩ para GND em IN1–IN4, ENA e ENB, para os motores não se mexerem durante o boot do ESP32; capacitor de 470–1000 µF na alimentação da ponte H.

Todos os pinos estão em [`config.h`](components/logic/include/config.h). Para inverter um motor ou eixo sem mexer nos fios, use `INVERT_LEFT`, `INVERT_RIGHT`, `INVERT_X` e `INVERT_Y`.

---

## Arquitetura do software

```
├── components/                 código compartilhado pelos dois firmwares
│   ├── protocol/               formato dos pacotes e CRC-8
│   └── logic/                  lógica pura (sem ESP-IDF), testável no PC
│       ├── include/config.h    TODOS os parâmetros e pinos
│       ├── joystick.c          normalização e zona morta
│       ├── mixer.c             mistura diferencial
│       ├── ramp.c              rampa de aceleração e intertravamento de inversão
│       ├── link.c              validação de pacotes e timeout do enlace
│       ├── state_machine.c     máquina de estados do carrinho
│       ├── telem.c             validação da telemetria (controle)
│       └── led_pattern.c       padrão do LED de estado (controle)
├── carrinho/main/              firmware do carrinho
│   ├── main.c                  laço de controle de 10 ms, rádio, telemetria, log
│   ├── motors.c                PWM (LEDC) e sentido da ponte H, freio
│   ├── sonar.c                 HC-SR04 por interrupção de GPIO
│   ├── battery.c               leitura da bateria (ADC calibrado)
│   ├── buzzer.c                buzina por PWM
│   └── bench.c                 modo de bancada (comandos simulados)
├── controle/main/              firmware do controle
│   ├── main.c                  boot, calibração, envio a 20 Hz
│   ├── joystick_adc.c          leitura do joystick pelo ADC1
│   ├── radio.c                 Wi-Fi + ESP-NOW
│   ├── ui.c                    telemetria, log e LED
│   └── t4.c                    teste de pacotes inválidos
├── test_apps/logic_host/       testes unitários (Unity)
└── docs/                       notas de desenvolvimento
```

**Decisão central:** toda a lógica de decisão fica em `components/logic`, em **funções puras** que recebem o tempo (`now_ms`) como parâmetro e não chamam o ESP-IDF. Os arquivos `main.c` só fazem entrada e saída. Assim a lógica é testada no PC, sem hardware.

### Tempo real

- O laço do carrinho é um `esp_timer` de **10 ms**: não bloqueia, não aloca memória e não imprime diretamente.
- O **log vai para uma fila** e é impresso por uma tarefa de baixa prioridade, porque a UART é lenta.
- O **HC-SR04 é lido por interrupção de GPIO** com `esp_timer`, sem espera ocupada, numa tarefa própria que publica só a leitura mais recente.
- Os **callbacks do ESP-NOW só copiam o pacote** para uma fila; o processamento acontece fora deles.

### Caminho de um comando

| Etapa | Onde | O que faz |
| --- | --- | --- |
| 1 | `joystick_adc.c` | Lê o ADC1 (média de 4 amostras); no boot calibra o centro |
| 2 | `joystick.c` | Normaliza para −100..100 e aplica a zona morta com reescala |
| 3 | `controle/main.c` | Monta o pacote (sequência, x, y, botão, CRC) e envia a cada 50 ms |
| 4 | `link.c` | Valida: MAC → tamanho → magic → tipo → CRC → sequência → faixa |
| 5 | `state_machine.c` | Decide o estado e o comando dos motores |
| 6 | `mixer.c` + `ramp.c` | Mistura os eixos e limita a aceleração |
| 7 | `motors.c` | Converte 1–100% em PWM de 60–100% e define o sentido |

---

## Máquina de estados do carrinho

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> PARADO: periféricos prontos (desarmado)
    PARADO --> OPERANDO: armado e joystick fora do centro
    OPERANDO --> PARADO: joystick no centro
    PARADO --> OBSTACULO: obstáculo ≤ 15 cm ou sensor inválido
    OPERANDO --> OBSTACULO: obstáculo ≤ 15 cm ou sensor inválido
    OBSTACULO --> PARADO: caminho livre e joystick no centro
    PARADO --> FALHA_COM: 300 ms sem pacote
    OPERANDO --> FALHA_COM: 300 ms sem pacote
    OBSTACULO --> FALHA_COM: 300 ms sem pacote
    FALHA_COM --> PARADO: enlace de volta e joystick no centro
```

| Estado | Motores | Observação |
| --- | --- | --- |
| **INIT** | Parados | Inicialização dos periféricos |
| **PARADO** | Parados (freio) | Começa **desarmado**: precisa receber o joystick no centro antes de andar |
| **OPERANDO** | Mistura com rampa | Segue o joystick |
| **OBSTACULO** | Para na entrada; depois só ré e giro | Todo comando de avanço é rejeitado e contado |
| **FALHA_COM** | Parados (freio) | Só sai com o enlace de volta **e** o joystick no centro |

**Parar é sempre imediato; acelerar é sempre gradual.** A implementação está em [`state_machine.c`](components/logic/state_machine.c).

---

## Protocolo de comunicação

Definido em [`protocol.h`](components/protocol/include/protocol.h). Estruturas compactas (`packed`), little-endian.

| Pacote | Direção | Frequência | Campos |
| --- | --- | --- | --- |
| Comando | Controle → carrinho | 20 Hz | magic `0xA5`, tipo, sequência, x, y, botões, CRC-8 |
| Telemetria | Carrinho → controle | 5 Hz | magic, tipo, sequência, estado, distância (cm), bateria (mV), rejeitados, CRC-8 |

Três defesas contra pacotes ruins:
- **MAC de origem:** cada placa só aceita pacotes da outra.
- **CRC-8** (polinômio 0x07): detecta dados corrompidos.
- **Número de sequência:** descarta pacotes atrasados ou repetidos.

---

## Parâmetros principais

Todos em [`config.h`](components/logic/include/config.h).

| Parâmetro | Valor | Função |
| --- | --- | --- |
| `CMD_PERIOD_MS` | 50 ms | Envio de comandos (20 Hz) |
| `TELEM_PERIOD_MS` | 200 ms | Telemetria (5 Hz) |
| `LINK_TIMEOUT_MS` | 300 ms | Perda de enlace |
| `CONTROL_PERIOD_MS` | 10 ms | Laço de controle do carrinho (100 Hz) |
| `DEADZONE_PCT` / `DEADZONE_X_PCT` | 20% / 25% | Zona morta dos eixos Y e X |
| `OBSTACLE_ENTER_CM` / `OBSTACLE_EXIT_CM` | 15 / 20 cm | Histerese do obstáculo |
| `SENSOR_PERIOD_MS` | 60 ms | Período do HC-SR04 |
| `SENSOR_FAIL_CYCLES` | 3 | Leituras para declarar o sensor inválido |
| `PWM_FREQ_HZ` | 20 kHz | PWM dos motores (acima da faixa audível) |
| `PWM_MIN_PCT` | 60% | PWM mínimo para vencer o atrito |
| `RAMP_UP_PCT_PER_S` | 200 %/s | Rampa de aceleração (0 → 100% em 0,5 s) |
| `REVERSE_DWELL_MS` | 50 ms | Pausa em zero antes de inverter o sentido |
| `CHANNEL` | 1 | Canal Wi-Fi do ESP-NOW |

---

## Como compilar e gravar

### Pré-requisitos

- [ESP-IDF v6.1](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/) instalado
- Terminal com o ambiente do ESP-IDF carregado (*ESP-IDF PowerShell* no Windows, ou `export.sh` / `export.ps1`)

### 1. Configurar os MACs das placas

Cada placa só aceita pacotes da outra, então o firmware precisa dos dois endereços MAC. Eles ficam num arquivo local, **fora do repositório**:

```sh
cp components/logic/include/config_macs.example.h components/logic/include/config_macs.h
```

1. Grave os dois firmwares uma primeira vez (passos 2 e 3). No boot, cada placa imprime o próprio MAC:
   - carrinho: `car_main: MAC do Carrinho: xx:xx:xx:xx:xx:xx`
   - controle: `radio: MAC do Controle: xx:xx:xx:xx:xx:xx`
2. Preencha o `config_macs.h`:
   ```c
   #define CONTROLLER_MAC { 0x.., 0x.., 0x.., 0x.., 0x.., 0x.. }
   #define CAR_MAC        { 0x.., 0x.., 0x.., 0x.., 0x.., 0x.. }
   ```
3. Recompile e grave **as duas** placas de novo.

Sem o arquivo, o build usa MACs zerados e mostra um aviso.

### 2. Carrinho

```sh
cd carrinho
idf.py set-target esp32          # só na primeira vez
idf.py build
idf.py -p <PORTA> flash monitor  # ex.: COM5 no Windows, /dev/ttyUSB0 no Linux
```

### 3. Controle

```sh
cd controle
idf.py set-target esp32          # só na primeira vez
idf.py build
idf.py -p <PORTA> flash monitor
```

> **Deixe o joystick solto no boot do controle.** Ele calibra o centro nos primeiros 0,5 s, e o log mostra `Centro calibrado: X=... Y=...` (valores perto de 2000).

---

## Modos de teste

Cada modo é um build separado, com pasta e `sdkconfig` próprios. Fora desses builds, o código de teste nem é compilado.

| Modo | Projeto | Para que serve |
| --- | --- | --- |
| **Bancada** | carrinho | Roda uma sequência de 9 comandos sozinho, sem o controle e sem rádio. **Use com as rodas fora do chão.** |
| **T4** | controle | 10 s depois do boot, envia 3 pacotes inválidos (sequência antiga, x = 120, CRC errado) e depois frente máxima e ré, para verificar a rejeição, a rampa e o intertravamento. **Rodas fora do chão.** |
| **Diagnóstico do joystick** | controle | O LED acende quando o joystick sai da zona morta, e o log mostra x/y a cada 500 ms. |

```sh
# Carrinho, modo de bancada
idf.py -B build_bench -D SDKCONFIG=build_bench/sdkconfig -D "SDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.bench" build
idf.py -B build_bench -D SDKCONFIG=build_bench/sdkconfig -p <PORTA> flash monitor

# Controle, teste T4
idf.py -B build_t4 -D SDKCONFIG=build_t4/sdkconfig -D "SDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.t4" build
idf.py -B build_t4 -D SDKCONFIG=build_t4/sdkconfig -p <PORTA> flash monitor

# Controle, diagnóstico do joystick
idf.py -B build_joy -D SDKCONFIG=build_joy/sdkconfig -D "SDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.joyled" build
idf.py -B build_joy -D SDKCONFIG=build_joy/sdkconfig -p <PORTA> flash monitor
```

### Log de eventos

O carrinho registra eventos com timestamp em ms, usados para medir os tempos de reação:

| Evento | Quando |
| --- | --- |
| `EVT link_lost` | O enlace caiu (300 ms sem pacote válido) |
| `EVT center_detected` | O joystick voltou ao centro |
| `EVT obstacle_enter dist=<cm>` | Entrada em OBSTACULO |
| `EVT motors_zero` | Os motores chegaram a zero |
| `EVT state <de>-><para>` | Mudança de estado |

O pino **DEBUG (GPIO 23)** muda de nível no mesmo instante do `EVT motors_zero`, para medição com analisador lógico.

---

## Testes

### Testes unitários

22 testes com [Unity](https://github.com/ThrowTheSwitch/Unity) em [`test_main.c`](test_apps/logic_host/main/test_main.c), cobrindo:
- normalização, zona morta, mistura e rampa;
- CRC-8, sequência e validação de pacotes;
- todas as transições da máquina de estados;
- reinício do controle depois de perder o enlace e boot sem controle;
- histerese do obstáculo, sensor inválido e recuperação;
- validação da telemetria, bit da buzina e padrão do LED.

Como a lógica não depende do ESP-IDF, os testes rodam **no PC** com `gcc` (no Git Bash, na raiz do repositório):

```bash
U=$IDF_PATH/components/unity/unity/src
mkdir -p test_apps/logic_host/host_build
gcc -std=c11 -Wall -Wextra -Werror -I$U -Icomponents/logic/include -Icomponents/protocol/include \
    $U/unity.c test_apps/logic_host/main/test_main.c components/logic/*.c components/protocol/crc8.c \
    -o test_apps/logic_host/host_build/test_logic.exe
./test_apps/logic_host/host_build/test_logic.exe
```

Resultado: **`22 Tests 0 Failures 0 Ignored OK`** (27/11/2026, gcc 16.1.0).

Também é possível rodar os mesmos testes no ESP32: `cd test_apps/logic_host && idf.py build flash monitor`.

### Ensaios de aceitação

| Ensaio | Requisito | Procedimento | Critério |
| --- | --- | --- | --- |
| **T1** | Perda de comando | Com o carrinho andando, desligar o controle. Religar com o joystick à frente: deve continuar parado até o joystick passar pelo centro. | Parada ≤ 500 ms após o último pacote |
| **T2** | Obstáculo | Avançar em velocidade máxima até um anteparo reto e medir a distância final. | ≥ 8 cm |
| **T3** | Partidas | 20 partidas seguidas dos dois motores, de zero ao máximo. | Nenhum reinício do ESP32 |
| **T4** | Pacotes inválidos | Build T4 no controle. | `rej` sobe 3; o carrinho não reage aos pacotes inválidos |
| **T5** | Sensor inválido | Soltar o fio do ECHO com o carrinho andando. | Bloqueia o avanço; libera ao reconectar |
| **T6** | Soltar o joystick | Soltar o joystick em movimento. | Parada ≤ 300 ms |

---

## Resultados

Teste funcional com as duas placas em 25/11/2026, com o carrinho de rodas levantadas e medições tiradas do log serial (resolução de 10 ms, a do laço de controle).

| Verificação | Resultado |
| --- | --- |
| Enlace ESP-NOW | **199 de 199** pacotes entregues em 10 s; telemetria a 5 Hz |
| Calibração do joystick | Centro em `X=1966 Y=1922` (faixa esperada: 1500 a 2600) |
| Andar e parar com o joystick | 4 ciclos PARADO → OPERANDO → PARADO; ao soltar, para e **continua parado** |
| **T6** – soltar o joystick → motores parados | **0 ms** de reação no carrinho (2 amostras); somando o envio do controle, **≤ 60 ms** (limite: 300 ms) |
| Obstáculo → motores parados | **0 ms** de reação (4 amostras) |
| Distância de detecção | **15 cm e 14 cm** (limiar: 15 cm) |
| Sensor com os motores ligados | 657 leituras seguidas, todas válidas |
| Boot sem controle | Entra em FALHA_COM aos 378 ms do boot (300 ms + subida do Wi-Fi) e fica parado |
| Retomada só pelo centro | Com o joystick fora do centro no boot, o carrinho rejeitou 3 comandos e só andou depois do centro |
| **T3** – reinícios | 0 brownout e 0 `Guru Meditation` em 40 s de uso (3 partidas) |

"0 ms" significa que os motores zeram no **mesmo ciclo de 10 ms** em que o evento acontece.

---

## Problemas encontrados e soluções

| Problema | Causa | Solução |
| --- | --- | --- |
| Motores chiavam e o sensor só detectava a 4–5 cm | PWM de 5 kHz: frequência audível e ruído elétrico no HC-SR04 | PWM a **20 kHz**: o chiado sumiu e a detecção voltou a 15 cm |
| Carrinho voltava a andar sozinho depois de soltar o joystick | A mola do joystick passava do centro, saindo da zona morta de 10% | Zona morta do eixo Y em **20%** |
| Carrinho virava ao tentar andar reto | Joystick levemente torto no eixo X | Zona morta do eixo X em **25%** |
| Carrinho não andava; calibração em `X=4095 Y=4095` | Joystick com defeito ou GND sem contato | Troca do joystick |
| Obstáculo liberado com a mão ainda na frente | O HC-SR04 dá leituras falsas com a mão ou superfícies inclinadas | Usar anteparo reto; a liberação exige 3 leituras seguidas acima de 20 cm |
| Rodas disparavam com a bateria fraca | Queda de tensão; hipótese de reinício do ESP32 com os pinos da ponte H soltos | Bateria carregada, alimentação separada para o ESP32 (GND comum), pull-down de 10 kΩ nos pinos da ponte H |
