# 🔌 Trilha 04 — Sistemas Embarcados: onde o código encontra o cobre

> *"Todo mundo programa para a tela. Pouca gente programa para o mundo físico — e o mundo físico não aceita `Ctrl+Z`."*

Esta é a trilha que **costura as outras três**. Aqui o terminal Linux ([01-linux-terminal.md](01-linux-terminal.md)) vira a sua bancada digital, o Python ([02-python.md](02-python.md)) vira ferramenta de prototipagem e automação, e o JavaScript ([03-javascript-web.md](03-javascript-web.md)) vira o painel que mostra o que o hardware está fazendo.

E se você vem da **assistência técnica** — conserta placa-mãe, mede trilha com multímetro, troca componente SMD, lê esquema elétrico — você não está começando do zero. Você está começando **na frente** de muita gente que só sabe programar.

---

## 🌍 Por que embarcados importam
Um **sistema embarcado** é um computador dedicado a uma tarefa específica, escondido dentro de outro equipamento. Você não "usa" o computador: você usa o produto, e o computador está lá dentro fazendo o trabalho.

Olhe ao redor — eles estão em todo lugar:

| Onde | O que o embarcado faz |
|---|---|
| 🚗 **Carros** | Dezenas de módulos eletrônicos (ECUs) conversando por barramento CAN: injeção, ABS, airbag, painel, multimídia |
| 💳 **Maquininhas de cartão** | Leitura de chip/NFC, criptografia, comunicação 4G/Wi-Fi, impressora térmica |
| 📡 **Roteadores e modems** | Quase sempre Linux embarcado, com firmware atualizável |
| 🏠 **Eletrodomésticos** | Lava-roupas, micro-ondas, ar-condicionado inverter, geladeiras "smart" |
| 🏥 **Medicina** | Monitores multiparamétricos, bombas de infusão, oxímetros — onde bug pode custar vidas |
| 🏭 **Indústria** | CLPs, inversores de frequência, sensores industriais, robôs, "Indústria 4.0" |
| 🌱 **Agro** | Monitoramento de solo, estações meteorológicas, telemetria de máquinas agrícolas |
| ⚡ **Energia** | Medidores inteligentes, inversores solares, controladores de carga |
| 🌐 **IoT** | Fechaduras, câmeras, tomadas inteligentes, rastreadores |
| 💻 **Dentro do próprio PC** | O EC (controlador embarcado) do notebook, o firmware do SSD, o controlador do teclado, a BIOS/UEFI |

Aquela última linha é importante para você: **a placa-mãe que você conserta já é cheia de sistemas embarcados**. O chip de BIOS que você regrava com programador, o controlador de super I/O, o EC do notebook — tudo isso tem firmware.

### 💼 E o mercado de trabalho?
Algumas funções que existem nessa área:

- **Desenvolvedor(a) de firmware** — C/C++ em microcontroladores.
- **Desenvolvedor(a) de Linux embarcado** — kernel, drivers, device tree, build de imagens.
- **Desenvolvedor(a)/técnico(a) de IoT** — sensores, conectividade, nuvem, dashboards.
- **Engenheiro(a)/analista de testes de hardware** — bancadas de teste automatizadas (HIL), muito Python.
- **Suporte técnico/campo de equipamentos eletrônicos** — porta de entrada natural para quem vem da assistência.
- **Analista de validação** — garantir que o produto funciona antes de ir para a fábrica.

O diferencial: é uma área onde **pouca gente domina os dois lados** (hardware + software). Quem domina, se destaca.

---

## 🧭 Como as trilhas se conectam
```mermaid
flowchart LR
    L["01 Linux e Terminal<br/>sua bancada digital"] --> P["02 Python<br/>automação e protótipo"]
    P --> J["03 JavaScript Web<br/>interfaces e dashboards"]
    J --> E["04 Embarcados<br/>tudo junto no mundo físico"]
    L -. "Linux embarcado,<br/>servidor caseiro" .-> E
    P -. "MicroPython,<br/>scripts de teste" .-> E
    J -. "painéis web<br/>para o hardware" .-> E
```
## 🧱 As camadas de um sistema embarcado
```mermaid
flowchart TB
    subgraph NUVEM["Nuvem / Web"]
        W["Dashboard JS, banco de dados, API"]
    end
    subgraph APP["Aplicação"]
        A["Sua lógica: ler sensor, decidir, agir, enviar"]
    end
    subgraph SO["Sistema Operacional ou RTOS"]
        S["Linux embarcado, FreeRTOS, Zephyr ou bare metal"]
    end
    subgraph FW["Firmware e Bootloader"]
        F["Bootloader, U-Boot, drivers, HAL, inicialização"]
    end
    subgraph HW["Hardware"]
        H["Microcontrolador ou SoC, memória, sensores, alimentação"]
    end
    HW --> FW --> SO --> APP --> NUVEM
```

Quem vem da bancada já conhece muito bem a camada de baixo. Este roteiro vai subindo, camada por camada.

---

## 🗣️ Qual linguagem para qual camada
| Camada | Linguagem principal | Por quê |
|---|---|---|
| Firmware / drivers / bare metal | **C** (e **C++**) | Controle total da memória, acesso direto a registradores, compiladores para qualquer chip. É o padrão da indústria. |
| Firmware (tendência) | **Rust** | Segurança de memória sem coletor de lixo. Crescendo em embarcados, com ecossistema `embedded-hal`, Embassy e suporte oficial a chips como o ESP32. |
| Prototipagem em microcontrolador | **MicroPython** / CircuitPython | Testa uma ideia em minutos, com REPL interativo direto na placa. |
| Testes, automação, ferramentas | **Python** | Scripts de bancada de teste, leitura de porta serial, análise de dados, gravação de firmware (o `esptool` é escrito em Python). |
| Interfaces e dashboards | **JavaScript** (HTML/CSS) | Painéis no navegador, páginas de configuração servidas pelo próprio dispositivo, apps de monitoramento. |
| Linux embarcado | **Shell** (sh/bash) | Scripts de inicialização, automação, diagnóstico, build de imagens. |

> 💡 **Resumo honesto:** se você quer emprego em firmware, **C é obrigatório**. Python e JavaScript são multiplicadores de produtividade. Rust é aposta de futuro.

---

## 🎮 Como usar este roteiro
- São **7 níveis** (0 a 6), cada um com 🎯 objetivo, 📚 tópicos, 💻 exemplos, 🕹️ missão, 🧰 vantagem de quem vem da bancada e ✅ checkpoint. Marque os `- [ ]` no seu fork trocando por `- [x]`.
- **Simule antes de comprar:** os níveis 1 a 3 podem ser feitos 100% no [Wokwi](https://wokwi.com), de graça. Só passe de nível quando responder ao checkpoint **sem consultar**.
- Faça o básico das trilhas de Linux e de Python antes do Nível 3 desta trilha.

---

## Nível 0 — Da bancada para o código
**🎯 Objetivo:** Traduzir o que você já sabe de eletrônica para a linguagem que o software usa: **nível lógico, pino, sinal, barramento**.

### 📚 Tópicos
- [ ] Tensão (V), corrente (A), resistência (Ω) e a Lei de Ohm: `V = R × I`
- [ ] Potência: `P = V × I` — por que um pino de microcontrolador não aguenta acionar um motor
- [ ] Calcular resistor de LED: `R = (Vfonte − Vled) / Iled`
- [ ] Níveis lógicos: **0 (LOW)** e **1 (HIGH)**, e a faixa "indefinida" entre eles
- [ ] **3,3 V vs 5 V**: ESP32 e Raspberry Pi Pico trabalham em 3,3 V e **não são tolerantes a 5 V** nos GPIOs; o Arduino Uno trabalha em 5 V
- [ ] Conversor de nível lógico (level shifter) e divisor resistivo para baixar 5 V → 3,3 V (só em sentido único)
- [ ] **Pull-up e pull-down**: por que uma entrada "solta" (flutuando) lê lixo
- [ ] Open-drain / coletor aberto (vai aparecer no I2C)
- [ ] Corrente máxima por pino (consulte sempre o datasheet) e por que usar transistor/MOSFET/relé para cargas maiores
- [ ] Diodo de roda livre (flyback) em cargas indutivas: relé, motor, solenoide
- [ ] GND comum: dois circuitos que conversam precisam compartilhar o terra
- [ ] Sistemas de numeração: binário, hexadecimal e decimal (`0xFF = 255 = 0b11111111`)
- [ ] **Microcontrolador vs microprocessador**

### Microcontrolador vs microprocessador
| | Microcontrolador (MCU) | Microprocessador / SoC (MPU) |
|---|---|---|
| Exemplos | ATmega328P (Arduino Uno), ESP32, RP2040 (Pico), STM32 | Processadores ARM de Raspberry Pi e Orange Pi, a CPU do PC |
| Memória | Flash e RAM **dentro** do chip (KB a poucos MB) | RAM e armazenamento **externos** (centenas de MB a GB) |
| Sistema | Bare metal ou RTOS | Normalmente Linux |
| Boot | Liga e roda em milissegundos | Liga, carrega bootloader, kernel, sistema: segundos |
| Consumo | Muito baixo (dá para rodar a pilha por meses) | Mais alto |
| Tempo real | Excelente, previsível | Depende (Linux comum não é tempo real rígido) |
| Quando usar | Ler sensor, controlar motor, produto simples e barato | Interface gráfica, rede complexa, câmera, banco de dados |

### 💻 Exemplo: calculando o resistor do LED
```text
Fonte 5 V, LED vermelho (~2 V), corrente desejada 15 mA
R = (5 - 2) / 0,015 = 200 Ω  → valor comercial: 220 Ω

Fonte 3,3 V, mesmo LED, 10 mA
R = (3,3 - 2) / 0,010 = 130 Ω → valor comercial: 150 Ω (ou 220 Ω, com brilho menor)
```
**🕹️ Missão:** Pegue uma placa-mãe sucateada e encontre, com o multímetro: um regulador de tensão, um cristal oscilador, o chip de BIOS (memória flash SPI de 8 pinos) e um resistor de pull-up. Anote as tensões que você mede com a placa energizada **em segurança** (ver seção especial). Você acabou de fazer engenharia reversa.

**🧰 Vantagem de quem vem da bancada:** Você já sabe que "não liga" pode ser curto, fonte, regulador ou firmware corrompido. Esse **raciocínio de diagnóstico por eliminação** é exatamente o que se usa para depurar firmware. E você já regravou BIOS com programador CH341A? Então você já gravou firmware em memória SPI.

### ✅ Checkpoint
- Por que ligar um sensor de 5 V direto no GPIO do ESP32 é má ideia?
- O que acontece com uma entrada digital sem pull-up nem pull-down?
- Qual a diferença prática entre ESP32 e Raspberry Pi 4?

---

## Nível 1 — Primeiro pisca-LED (sem gastar nada)
**🎯 Objetivo:** Escrever, compilar e rodar seu primeiro firmware — **num simulador gratuito** — em C (Arduino) e em MicroPython.

### 📚 Tópicos
- [ ] Criar conta gratuita e usar o [Wokwi](https://wokwi.com) (simula Arduino, ESP32, Raspberry Pi Pico e vários sensores)
- [ ] Conhecer o [Tinkercad Circuits](https://www.tinkercad.com/circuits) (bom para Arduino Uno e eletrônica básica com multímetro virtual)
- [ ] Estrutura de um sketch Arduino: `setup()` roda uma vez, `loop()` roda para sempre
- [ ] Tipos básicos de C: `int`, `unsigned long`, `bool`, `const`
- [ ] `pinMode`, `digitalWrite`, `digitalRead`, `delay`
- [ ] Monitor serial: `Serial.begin(115200)` e `Serial.println()` — seu `print` de depuração
- [ ] Por que `delay()` trava tudo e como usar `millis()` no lugar
- [ ] O que é o REPL do MicroPython e como testar comandos ao vivo
- [ ] Instalar a [Arduino IDE](https://docs.arduino.cc) e o [Thonny](https://thonny.org) (editor Python que grava MicroPython na placa)

### 💻 Exemplo: pisca-LED em C (Arduino Uno)
```cpp
const int LED = 13;  // no Uno, o LED da placa fica no pino 13

void setup() {
  pinMode(LED, OUTPUT);
  Serial.begin(115200);
  Serial.println("Firmware iniciado!");
}

void loop() {
  digitalWrite(LED, HIGH);
  delay(500);
  digitalWrite(LED, LOW);
  delay(500);
}
```
### 💻 Exemplo: piscar sem travar, usando `millis()`
```cpp
const int LED = 13;
unsigned long ultimoTempo = 0;
const unsigned long INTERVALO = 500;  // ms
bool estado = false;

void setup() {
  pinMode(LED, OUTPUT);
}

void loop() {
  unsigned long agora = millis();
  if (agora - ultimoTempo >= INTERVALO) {  // subtração é segura mesmo quando millis() "dá a volta"
    ultimoTempo = agora;
    estado = !estado;
    digitalWrite(LED, estado ? HIGH : LOW);
  }
  // aqui o loop continua livre para ler botões, sensores etc.
}
```
### 💻 Exemplo: o mesmo em MicroPython (Raspberry Pi Pico)
```python
from machine import Pin
import time

led = Pin(25, Pin.OUT)   # LED da placa no Pico; no Pico W use Pin("LED", Pin.OUT)

while True:
    led.toggle()
    time.sleep(0.5)
```
**🕹️ Missão:** No Wokwi, monte um **semáforo** com 3 LEDs (com resistores!) e um botão de pedestre. Faça uma versão com `delay()` e outra com `millis()`. Note como o botão só responde direito na segunda.

**🧰 Vantagem de quem vem da bancada:** No simulador, LED sem resistor "funciona". Na vida real, você sabe que queima. Mantenha o hábito de montar **como se fosse real**.

### ✅ Checkpoint
- Por que `delay(5000)` é um problema num equipamento com botão?
- Qual a diferença entre `setup()` e `loop()`?
- Para que serve o monitor serial?

---

## Nível 2 — Conversando com o mundo: GPIO, PWM, ADC e interrupções
**🎯 Objetivo:** Dominar as quatro formas básicas de um microcontrolador interagir com o mundo físico.

### 📚 Tópicos
- [ ] **GPIO de entrada**: `INPUT`, `INPUT_PULLUP`; botão com pull-up interno lê `LOW` quando pressionado
- [ ] **Debounce**: contato mecânico "quica" por alguns milissegundos — trate por software (tempo) ou hardware (RC)
- [ ] **GPIO de saída**: acionar LED, transistor, relé (sempre com driver e diodo de roda livre)
- [ ] **PWM** (modulação por largura de pulso): duty cycle, frequência; controlar brilho de LED, velocidade de motor DC, posição de servo
- [ ] No Uno, `analogWrite()` gera PWM de 8 bits (0–255) só nos pinos marcados com `~`
- [ ] **ADC** (conversor analógico-digital): resolução (Uno: 10 bits, 0–1023; ESP32 e Pico: 12 bits), tensão de referência, ruído
- [ ] O ADC do ESP32 não é linear perto dos extremos — calibre ou use sensor digital quando precisar de precisão
- [ ] No ESP32, os GPIOs 34 a 39 são **somente entrada** e não têm pull-up/pull-down interno
- [ ] **Interrupções**: o hardware "chama" uma função quando um evento acontece, em vez de você ficar perguntando (polling)
- [ ] Regras de ouro da ISR (rotina de interrupção): curta, sem `delay`, sem `Serial.print`, variáveis compartilhadas como `volatile`
- [ ] Timers de hardware e watchdog (o "cão de guarda" que reinicia o chip se o firmware travar)

### 💻 Exemplo: botão com pull-up interno e interrupção (Arduino)
```cpp
const int BOTAO = 2;   // no Uno, pinos 2 e 3 têm interrupção externa
const int LED = 13;

volatile bool apertou = false;          // volatile: alterada dentro da ISR
volatile unsigned long ultimoAperto = 0;

void aoApertar() {                       // ISR: curta e rápida
  unsigned long agora = millis();
  if (agora - ultimoAperto > 200) {      // debounce simples de 200 ms
    apertou = true;
    ultimoAperto = agora;
  }
}

void setup() {
  pinMode(LED, OUTPUT);
  pinMode(BOTAO, INPUT_PULLUP);          // solto = HIGH, apertado = LOW
  attachInterrupt(digitalPinToInterrupt(BOTAO), aoApertar, FALLING);
  Serial.begin(115200);
}

void loop() {
  if (apertou) {
    apertou = false;
    digitalWrite(LED, !digitalRead(LED));
    Serial.println("Botao!");            // o print fica FORA da ISR
  }
}
```
### 💻 Exemplo: PWM e ADC em MicroPython (ESP32)
```python
from machine import Pin, PWM, ADC
import time

led = PWM(Pin(2), freq=1000)        # PWM de 1 kHz no GPIO2
pot = ADC(Pin(34))                  # potenciômetro no GPIO34 (somente entrada)
pot.atten(ADC.ATTN_11DB)            # amplia a faixa de leitura até ~3,3 V

while True:
    leitura = pot.read_u16()        # 0 a 65535
    led.duty_u16(leitura)           # brilho proporcional ao potenciômetro
    print("ADC:", leitura)
    time.sleep_ms(100)
```
> Em MicroPython, interrupção é assim: `botao.irq(trigger=Pin.IRQ_FALLING, handler=minha_funcao)`.

**🕹️ Missão:** Monte um **dimmer inteligente**: potenciômetro controla o brilho de um LED via PWM, e um botão (por interrupção) alterna entre modo "manual" e modo "respiração" (brilho sobe e desce sozinho). Faça no Wokwi em C **e** em MicroPython e compare.

**🧰 Vantagem de quem vem da bancada:** PWM é exatamente o que você vê no gate dos MOSFETs do VRM da placa-mãe. Você já sabe que um sinal "chaveado" rápido pode entregar uma tensão média controlada. Agora você vai **gerar** esse sinal.

### ✅ Checkpoint
- Qual a diferença entre polling e interrupção?
- Por que variáveis usadas dentro e fora da ISR devem ser `volatile`?
- Com duty cycle de 25% em 3,3 V, qual a tensão média aproximada?

---

## Nível 3 — Protocolos, sensores e atuadores
**🎯 Objetivo:** Fazer o microcontrolador conversar com outros chips usando os protocolos que aparecem em qualquer placa — inclusive na placa-mãe.

### 📚 Tópicos
- [ ] **UART (serial)**: TX de um no RX do outro (cruzado), GND comum, baud rate (9600, 115200), formato `8N1`
- [ ] Conversores USB-serial (CH340, CP2102, FT232) e por que o Linux os mostra como `/dev/ttyUSB0` ou `/dev/ttyACM0`
- [ ] **I2C**: dois fios (SDA e SCL), barramento compartilhado, endereços de 7 bits, open-drain com **resistores de pull-up** (comum: 4,7 kΩ), velocidades de 100 kHz e 400 kHz
- [ ] **SPI**: SCK, MOSI, MISO e CS (nomes novos: COPI/CIPO), rápido, full-duplex, um CS por dispositivo — o chip de BIOS é SPI!
- [ ] **1-Wire**: um fio de dados + GND, endereço único de 64 bits por dispositivo (ex.: sensor DS18B20)
- [ ] **CAN (visão geral)**: barramento diferencial (CAN_H/CAN_L), terminação de 120 Ω nas duas pontas, usado em carros (OBD-II) e indústria; o ESP32 tem controlador CAN interno (chamado TWAI), precisando só de um transceptor
- [ ] Ler datasheet: pinagem, tensões, registradores, diagrama de tempo
- [ ] Sensores comuns e baratos: DHT22 (temperatura/umidade), DS18B20 (temperatura), BME280 (pressão/temperatura/umidade, I2C), HC-SR04 (distância por ultrassom, 5 V), LDR, PIR
- [ ] Atuadores: relé (com módulo e optoacoplador), servo, motor DC com ponte H, motor de passo com driver, buzzer, displays (OLED SSD1306 I2C, LCD 16x2)
- [ ] Bibliotecas: usar, ler o código-fonte e entender o que elas escrevem nos registradores do sensor

### Tabela-resumo dos protocolos
| Protocolo | Fios | Velocidade típica | Topologia | Onde você já viu |
|---|---|---|---|---|
| UART | TX, RX, GND | 9600 a 115200 bps (ou mais) | Ponto a ponto | Console serial de roteador, debug de placa |
| I2C | SDA, SCL, GND | 100 kHz / 400 kHz | Barramento, vários dispositivos | SPD dos pentes de memória (SMBus, derivado do I2C), sensores |
| SPI | SCK, MOSI, MISO, CS | MHz | Um mestre, CS por escravo | Chip de BIOS, cartão SD, displays |
| 1-Wire | DADOS, GND | Baixa | Barramento | Sensores de temperatura, chaves iButton |
| CAN | CAN_H, CAN_L | Até 1 Mbps (CAN clássico) | Barramento diferencial | Carros, máquinas industriais |

### 💻 Exemplo: escaneando o barramento I2C (MicroPython, ESP32)
```python
from machine import Pin, I2C

i2c = I2C(0, scl=Pin(22), sda=Pin(21), freq=400_000)
enderecos = i2c.scan()
print("Dispositivos encontrados:", [hex(e) for e in enderecos])
# Um OLED SSD1306 costuma aparecer em 0x3c; um BME280 em 0x76 ou 0x77
```
### 💻 Exemplo: lendo DS18B20 via 1-Wire (MicroPython)
```python
from machine import Pin
import onewire, ds18x20, time

sensor = ds18x20.DS18X20(onewire.OneWire(Pin(4)))  # lembre do pull-up de 4,7 kΩ no fio de dados
roms = sensor.scan()
print("Sensores:", roms)

while True:
    sensor.convert_temp()
    time.sleep_ms(750)                 # tempo de conversão em resolução de 12 bits
    for rom in roms:
        print("Temperatura: %.2f °C" % sensor.read_temp(rom))
    time.sleep(2)
```
### 💻 Exemplo: lendo a serial do microcontrolador com Python no PC
```python
# pip install pyserial
import serial

with serial.Serial("/dev/ttyUSB0", 115200, timeout=1) as porta:  # no Windows: "COM3", por exemplo
    while True:
        linha = porta.readline().decode(errors="ignore").strip()
        if linha:
            print("Placa disse:", linha)
```
> 🐧 No Linux, se der "Permission denied" em `/dev/ttyUSB0`, adicione seu usuário ao grupo `dialout`: `sudo usermod -aG dialout $USER` e faça logout/login. (Grupos e permissões estão na [trilha de Linux](01-linux-terminal.md).)

### 💻 Exemplo: brincando de CAN sem hardware nenhum (Linux, SocketCAN)
```bash
sudo apt install can-utils
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0

# terminal 1: escutar o barramento virtual
candump vcan0

# terminal 2: enviar um quadro com ID 0x123 e 4 bytes de dados
cansend vcan0 123#DEADBEEF
```
**🕹️ Missão:** Monte no Wokwi uma **mini estação meteorológica**: sensor de temperatura e umidade + display OLED I2C mostrando os valores + LED que acende acima de 30 °C. Depois envie os dados pela serial e leia com o script Python acima (na placa real, quando tiver).

**🧰 Vantagem de quem vem da bancada:** Você já sabe que o chip de BIOS é uma flash SPI e que o SPD da memória fala SMBus/I2C. Quando um protocolo "não funciona", você vai pensar primeiro em **solda fria, pull-up faltando, GND não comum e tensão errada** — e na maioria das vezes vai acertar.

### ✅ Checkpoint
- Por que I2C precisa de resistores de pull-up?
- Ao ligar UART entre duas placas, como ficam TX e RX?
- Quantos dispositivos SPI dá para ligar e o que limita isso?
- Para que servem os resistores de 120 Ω no CAN?

---

## Nível 4 — Conectado: Wi-Fi, MQTT, IoT e dashboards
**🎯 Objetivo:** Tirar o dado do microcontrolador e levá-lo até um servidor e uma página web. É aqui que **Python e JavaScript entram com força**.

### 📚 Tópicos
- [ ] Gravar o firmware MicroPython no ESP32 com `esptool` e no Pico arrastando o arquivo `.uf2` (segurando BOOTSEL)
- [ ] Usar o `mpremote` para copiar arquivos e abrir o REPL; `boot.py` e `main.py` (o que roda ao ligar)
- [ ] Wi-Fi no ESP32 e no Pico W (modo estação e access point); Bluetooth Low Energy (serviços e características)
- [ ] Redes: IP, DHCP, DNS, portas, TCP vs UDP (revise na trilha de Linux)
- [ ] HTTP: o dispositivo como cliente (envia dados para uma API) e como servidor (página de configuração)
- [ ] **MQTT**: broker, publicar (publish), assinar (subscribe), tópicos hierárquicos (`casa/oficina/temperatura`), curingas `+` e `#`, QoS 0/1/2, mensagem retida, "last will"
- [ ] Broker [Mosquitto](https://mosquitto.org) rodando no seu servidor Linux
- [ ] Formatos de dados: JSON (fácil) vs binário (compacto)
- [ ] Dashboard web: `fetch` em JavaScript, atualização periódica, gráfico (Chart.js ou SVG/canvas na mão)
- [ ] Alternativas prontas para conhecer: Node-RED, Home Assistant, Grafana

### 💻 Exemplo: gravando MicroPython no ESP32 pelo terminal
```bash
pip install esptool mpremote
# Baixe o firmware .bin do ESP32 na página oficial de downloads do MicroPython
esptool --chip esp32 --port /dev/ttyUSB0 erase-flash
esptool --chip esp32 --port /dev/ttyUSB0 write-flash -z 0x1000 ESP32_GENERIC-xxxx.bin
# Versões antigas do esptool usam "esptool.py" e "erase_flash"/"write_flash"
# O endereço 0x1000 vale para o ESP32 clássico; outras variantes (S3, C3...) usam 0x0 — confira na página de download

mpremote connect /dev/ttyUSB0 repl          # abre o REPL (Ctrl+] para sair)
mpremote connect /dev/ttyUSB0 cp main.py :main.py
```
> O código completo de Wi-Fi + MQTT no ESP32 está no [projeto final](#-projeto-final-integrador-estação-de-monitoramento).

**🕹️ Missão:** Instale o Mosquitto no seu PC/servidor Linux, assine um tópico com `mosquitto_sub -h localhost -t 'casa/#' -v` e publique com `mosquitto_pub -h localhost -t casa/teste -m "ola"`. Depois faça o ESP32 publicar ali. Por fim, crie uma página HTML simples que mostre o último valor (o projeto final mostra o caminho completo).

**🧰 Vantagem de quem vem da bancada:** Wi-Fi instável em dispositivo IoT muitas vezes é **alimentação**: o ESP32 puxa picos de corrente ao transmitir e uma fonte fraca ou cabo USB ruim causa reinícios ("brownout"). Você vai olhar para a fonte antes de culpar o código — e vai economizar horas.

### ✅ Checkpoint
- Qual a diferença entre publicar e assinar no MQTT? O que o broker faz?
- O que significa o tópico `casa/+/temperatura`? E `casa/#`?
- Por que um navegador não fala MQTT "puro" via TCP, e quais as saídas (WebSockets no broker, ou uma API HTTP intermediária)?

---

## Nível 5 — Linux embarcado e C de verdade
**🎯 Objetivo:** Subir para o mundo dos SoCs com Linux (Raspberry Pi, Orange Pi) e, ao mesmo tempo, descer para o C "de baixo nível": ponteiros, memória e registradores.

### 📚 Tópicos — Linux embarcado
- [ ] Diferença entre Raspberry Pi (documentação e comunidade enormes) e Orange Pi/outros (mais baratos, suporte de software varia)
- [ ] Gravar imagem no cartão SD (Raspberry Pi Imager), acesso headless via SSH
- [ ] Processo de boot: no PC é BIOS/UEFI → bootloader → kernel → init (systemd). Em placas ARM: ROM interna → bootloader (frequentemente **U-Boot**) → kernel + **device tree** → rootfs → init
- [ ] O Raspberry Pi tem boot próprio (firmware/EEPROM do fabricante) e não usa U-Boot por padrão; muitas outras placas ARM usam U-Boot
- [ ] **Device tree**: arquivo que descreve o hardware para o kernel (quais periféricos existem, em quais endereços, em quais pinos), arquivos `.dts`/`.dtb` e **overlays**
- [ ] Ativar interfaces no Raspberry Pi com `raspi-config` ou editando `config.txt` (nas versões recentes do Raspberry Pi OS fica em `/boot/firmware/config.txt`)
- [ ] GPIO no Linux moderno: biblioteca **libgpiod** (`gpiodetect`, `gpioinfo`, `gpioset`, `gpioget`); a antiga interface `/sys/class/gpio` está obsoleta
- [ ] Em Python no Raspberry Pi: biblioteca `gpiozero`
- [ ] I2C no Linux: `i2cdetect -y 1` (pacote `i2c-tools`)
- [ ] Logs e diagnóstico: `dmesg`, `journalctl`, `lsmod`, `/proc` e `/sys`
- [ ] Serviços com **systemd** para o seu programa subir no boot
- [ ] Cross-compilação: compilar no PC (x86) para rodar na placa (ARM)
- [ ] Construindo sua própria distribuição: **Buildroot** (simples, rápido, ótimo para aprender) e **Yocto Project** (poderoso, padrão em muitas empresas, curva de aprendizado alta)
- [ ] Noções de módulos e drivers de kernel

### 📚 Tópicos — C mais a fundo
- [ ] Ponteiros, endereço (`&`), desreferência (`*`), aritmética de ponteiros; arrays, strings terminadas em `'\0'`, `sizeof`
- [ ] Tipos de tamanho fixo (`uint8_t`, `uint32_t`, `int32_t` de `<stdint.h>`); `struct`, `union`, `enum`, `typedef`
- [ ] Mapa de memória: `.text` (código, na flash), `.data`, `.bss`, stack e heap (na RAM)
- [ ] Por que evitar `malloc` em microcontrolador com pouca RAM (fragmentação). O Arduino Uno tem só 2 KB de SRAM!
- [ ] `volatile` e **registradores mapeados em memória**
- [ ] **Operações bit a bit**: `&`, `|`, `^`, `~`, `<<`, `>>`
- [ ] `static`, `const`, `extern` e organização em `.h`/`.c`
- [ ] Compilação: pré-processador → compilador → montador → linker; `.elf`, `.bin`, `.hex`; `Makefile`; ferramentas `gcc`, `arm-none-eabi-gcc`, `objdump`, `size`, `nm`

### 💻 Exemplo: manipulação de bits (o pão com manteiga do firmware)
```c
#include <stdint.h>
#define BIT(n) (1U << (n))

// Registrador mapeado em memória (endereço FICTÍCIO; o real está no datasheet).
// volatile obriga o compilador a realmente ler/escrever no hardware toda vez.
#define GPIO_SAIDA (*(volatile uint32_t *)0x40001000u)

void exemplo(void) {
    uint8_t reg = 0x00;
    reg |=  BIT(5);                    // liga o bit 5     -> 0b00100000
    reg &= ~BIT(5);                    // desliga o bit 5  -> 0b00000000
    reg ^=  BIT(3);                    // inverte o bit 3  -> 0b00001000
    if (reg & BIT(3)) { /* bit 3 ligado */ }
    uint8_t alto = (reg >> 4) & 0x0F;  // extrai os 4 bits mais altos
    (void)alto;
    GPIO_SAIDA |= BIT(7);              // liga o pino 7 no "hardware"
}
```
### 💻 Exemplo: piscar o LED do Uno direto no registrador (sem `digitalWrite`)
```c
#include <avr/io.h>
#include <util/delay.h>

int main(void) {
    DDRB |= (1 << DDB5);          // pino 13 do Uno = PB5 como saída
    while (1) {
        PORTB ^= (1 << PORTB5);   // inverte o estado do pino
        _delay_ms(500);
    }
}
```
### 💻 Exemplo: GPIO no Linux (Raspberry Pi)
```bash
sudo apt install gpiod
gpiodetect                    # lista os controladores de GPIO
gpioinfo                      # lista as linhas (pinos) e quem está usando
# libgpiod v2:  gpioset -c gpiochip0 17=1
# libgpiod v1:  gpioset gpiochip0 17=1
# confira a versão com: gpioset --version
```
```python
# Python no Raspberry Pi com gpiozero
from gpiozero import LED, Button
from signal import pause

led = LED(17)
botao = Button(27)          # usa pull-up interno por padrão
botao.when_pressed = led.toggle
pause()
```
### 💻 Exemplo: seu programa como serviço systemd
```ini
# /etc/systemd/system/coletor.service
[Unit]
Description=Coletor de sensores
After=network-online.target
Wants=network-online.target

[Service]
User=pi
WorkingDirectory=/home/pi/coletor
ExecStart=/home/pi/coletor/.venv/bin/python coletor.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now coletor.service
journalctl -u coletor.service -f
```
### 🕹️ Missão
1. Num Raspberry Pi (ou outra placa com Linux), ative o 1-Wire com `dtoverlay=w1-gpio` no `config.txt` (usa o GPIO4 por padrão), ligue um DS18B20 e encontre o sensor em `/sys/bus/w1/devices/`. Leia a temperatura com `cat` e depois com Python.
2. Sem placa? Use a [documentação de treinamento gratuita da Bootlin](https://bootlin.com/docs/) e gere uma imagem com **Buildroot** para QEMU no seu PC.

**🧰 Vantagem de quem vem da bancada:** Você sabe que o PC passa por POST, procura boot e só depois carrega o sistema. O boot de uma placa ARM é a mesma ideia com outros nomes. E quando a placa "não sobe", você vai saber usar o **console serial (UART)** dela para ver exatamente onde parou — técnico de roteador faz isso há anos.

### ✅ Checkpoint
- O que é o device tree e por que o kernel precisa dele em placas ARM?
- Qual a diferença entre Buildroot e Yocto?
- O que faz `reg &= ~(1 << 4);`?
- Por que um registrador de hardware precisa ser acessado por um ponteiro `volatile`?

---

## Nível 6 — Avançadíssimo
**🎯 Objetivo:** Pensar como engenheiro(a) de firmware profissional: tempo real, depuração de verdade, energia, atualização remota, segurança e testes.

### 📚 Tópicos — RTOS
- [ ] Por que um **RTOS** (sistema operacional de tempo real): várias tarefas com prioridades e prazos previsíveis
- [ ] **FreeRTOS**: tarefas, escalonador preemptivo, prioridades, `vTaskDelay`, filas (queues), semáforos, mutex, timers de software
- [ ] O ESP-IDF (framework oficial do ESP32) já roda FreeRTOS por baixo — e o core Arduino do ESP32 também
- [ ] Problemas clássicos: condição de corrida, deadlock, inversão de prioridade, estouro de pilha
- [ ] **Zephyr RTOS**: projeto da Linux Foundation, usa devicetree e Kconfig (conceitos parecidos com o kernel Linux), ferramenta `west`
- [ ] Bare metal vs RTOS vs Linux: quando escolher cada um

### 💻 Exemplo: duas tarefas e uma fila no FreeRTOS (ESP-IDF)
```c
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "freertos/queue.h"
#include <stdio.h>

static QueueHandle_t fila;

static void tarefa_sensor(void *arg) {
    int leitura = 0;
    while (1) {
        leitura++;                                    // simula uma leitura de sensor
        xQueueSend(fila, &leitura, portMAX_DELAY);
        vTaskDelay(pdMS_TO_TICKS(1000));              // dorme 1 s sem travar o processador
    }
}

static void tarefa_envio(void *arg) {
    int valor;
    while (1) {
        if (xQueueReceive(fila, &valor, portMAX_DELAY) == pdTRUE) {
            printf("Recebi leitura: %d\n", valor);
        }
    }
}

void app_main(void) {
    fila = xQueueCreate(10, sizeof(int));
    // No ESP-IDF o tamanho de pilha é em BYTES; no FreeRTOS "puro" é em palavras (words)
    xTaskCreate(tarefa_sensor, "sensor", 2048, NULL, 5, NULL);
    xTaskCreate(tarefa_envio,  "envio",  2048, NULL, 4, NULL);
}
```
### 📚 Tópicos — Depuração profissional
- [ ] **JTAG** e **SWD**: interfaces para parar o processador, ler memória e registradores, colocar breakpoints
- [ ] Sondas baratas: um segundo Raspberry Pi Pico com o firmware *debugprobe* vira sonda SWD; o Raspberry Pi Debug Probe é a versão oficial; clones de ST-Link para STM32
- [ ] **OpenOCD** + **GDB**: `target extended-remote :3333`, `monitor reset halt`, `load`, `break main`, `continue`, `bt`, `info registers`, `x/16x 0x20000000`
- [ ] **Analisador lógico** barato (clones USB de 8 canais) com o software livre [sigrok/PulseView](https://sigrok.org): decodifica UART, I2C, SPI e 1-Wire na tela
- [ ] **Osciloscópio**: ver ruído, ripple, tempo de subida, sinais analógicos; kits DSO de baixo custo servem para aprender, mas têm banda limitada
- [ ] Depuração por "printf" vs depuração por hardware; logs com níveis
- [ ] Análise de crash: hard fault, backtrace, core dump (o ESP-IDF decodifica o backtrace automaticamente no monitor)

### 📚 Tópicos — Energia, OTA, segurança, testes e Rust
- [ ] **Medir consumo**: multímetro **em série** na escala de mA/µA (cuidado com a queda de tensão no shunt); autonomia ≈ capacidade (mAh) ÷ corrente média (mA), com margem
- [ ] **Baixo consumo**: light sleep e deep sleep (no ESP32 com MicroPython: `machine.deepsleep(ms)`); LDO vs regulador chaveado (eficiência e corrente quiescente); brownout durante escrita na flash
- [ ] **OTA em esquema A/B**: grava na partição inativa, troca e, se a nova falhar, faz **rollback** (o ESP-IDF tem partições `ota_0`/`ota_1`); no Linux embarcado: RAUC, SWUpdate, Mender; firmware **assinado**
- [ ] **Segurança em IoT**: nada de senha padrão; credenciais únicas por dispositivo; nunca versionar senha de Wi-Fi ou chaves no Git
- [ ] MQTT com usuário/senha, **TLS** (porta 8883) e ACL por tópico; secure boot e criptografia da flash (o ESP32 tem os dois); proteger JTAG/UART no produto final; rede separada para IoT; estudar o **OWASP IoT Top 10**
- [ ] **Testes**: separar lógica de hardware (camada HAL) para testar no PC; testes unitários em C com **Unity** (ThrowTheSwitch) ou [PlatformIO](https://platformio.org); emulação com QEMU, [Renode](https://renode.io) e Wokwi
- [ ] **HIL (hardware-in-the-loop)**: script Python que grava o firmware, manda comandos pela serial e confere as respostas; CI (GitHub Actions) compilando o firmware a cada commit
- [ ] **Rust embarcado (tendência)**: elimina classes inteiras de bugs de memória em tempo de compilação; `no_std`, `embedded-hal`, PAC/HAL por família de chip
- [ ] Ecossistema Rust: framework assíncrono [Embassy](https://embassy.dev), [probe-rs](https://probe.rs) para gravar/depurar, `esp-hal` para ESP32, suporte a RP2040/RP2350 e STM32; livro gratuito [The Embedded Rust Book](https://docs.rust-embedded.org/book/)

**🕹️ Missão:** Pegue o projeto final (abaixo) e transforme-o em "produto": firmware em C com FreeRTOS (uma tarefa lê o sensor, outra publica no MQTT), deep sleep entre leituras, OTA funcionando, MQTT com senha, e um teste HIL em Python que confere se o dispositivo responde pela serial. Use o analisador lógico para **ver** a conversa 1-Wire/I2C acontecendo.

**🧰 Vantagem de quem vem da bancada:** Osciloscópio, multímetro em série, solda em ponto de teste para pegar o UART ou o SWD de uma placa — isso é rotina para você e é **assustador** para muito programador. Em entrevistas de embarcados, saber usar instrumento de bancada é diferencial de verdade.

### ✅ Checkpoint
- O que é inversão de prioridade e como um mutex com herança de prioridade ajuda?
- Como funciona o rollback numa atualização OTA A/B?
- Como você descobriria, com um analisador lógico, se um sensor I2C está respondendo (ACK) ou não (NACK)?
- Cite três medidas de segurança para um dispositivo IoT doméstico.

---

## 🛠️ Especial: Reaproveitando placas-mãe velhas
Aquela pilha de placas na sua bancada pode virar **seu primeiro servidor Linux** — o coração do projeto final.

### ⚠️ Avisos de segurança elétrica (leia antes de tudo)
- **Nunca abra a fonte ATX** se não tiver treinamento específico: os capacitores do primário podem guardar tensão perigosa (centenas de volts) mesmo **desligada da tomada**.
- Sempre **desligue da tomada** antes de mexer em componentes; espere os LEDs de standby apagarem.
- Use **pulseira antiestática** e manta aterrada; descarga eletrostática mata memória e chipset sem fazer barulho.
- Capacitor estufado ou vazado pode estourar ao ser energizado: troque **antes** de testar.
- Baterias de lítio (CMOS, notebook) não podem ser curto-circuitadas, perfuradas ou aquecidas.
- Ao soldar, use exaustão/ventilação: fumaça de fluxo e de solda com chumbo faz mal.
- Use extensão com disjuntor/filtro e não deixe placa sem gabinete em cima de superfície condutiva.
- Teste de fonte com "clipe no fio verde" é prática comum, mas **prefira um testador de fonte ATX** barato; na dúvida, não improvise.

### ✅ Checklist de diagnóstico seguro
- [ ] **Inspeção visual** com lupa e boa luz: capacitores estufados/vazando, componentes queimados, marcas de queimado perto do VRM e do conector de alimentação, trilhas rompidas, oxidação, pinos tortos no soquete
- [ ] **Teste de resistência a frio** (desligada): procure curto nas linhas de 12 V, 5 V, 3,3 V e Vcore em relação ao GND
- [ ] **Fonte**: teste com testador ou meça as tensões principais (12 V, 5 V, 3,3 V e o 5 V standby) sob carga; fonte ruim é causa nº 1 de servidor caseiro instável
- [ ] **CMOS**: a bateria CR2032 deve medir perto de 3 V (abaixo disso, troque); limpe o CMOS (jumper ou retirando a bateria) para eliminar configuração corrompida da BIOS/UEFI
- [ ] **Configuração mínima**: placa + processador + cooler + **um** pente de memória + vídeo (onboard, se houver) — sem discos, sem placas extras
- [ ] **POST**: bips, LEDs de diagnóstico ou placa de debug (POST code) para localizar onde para
- [ ] **BIOS/UEFI**: se corrompida, regravar com programador SPI (CH341A ou similar) usando o arquivo correto **da mesma revisão de placa**; atenção à tensão do chip (alguns são 1,8 V e precisam de adaptador)
- [ ] **Memória**: rodar o [Memtest86+](https://www.memtest.org) (livre e gratuito) por pelo menos um ciclo completo; idealmente várias horas. Erro = troque ou isole o pente
- [ ] **Discos**: verificar a saúde com o `smartctl` ([smartmontools](https://www.smartmontools.org)), exemplos abaixo
- [ ] **Temperatura**: trocar pasta térmica, limpar dissipadores, conferir ventoinhas; servidor fica ligado 24 h
- [ ] **Teste de estresse** depois de instalar o Linux (ex.: `stress-ng`) observando temperatura com `sensors` (pacote `lm-sensors`)

### 💻 Verificando discos com smartctl
```bash
sudo apt install smartmontools
sudo smartctl -H /dev/sda          # veredito geral de saúde
sudo smartctl -a /dev/sda          # identificação + todos os atributos
sudo smartctl -t long /dev/sda     # autoteste longo (pode levar horas); -t short leva poucos minutos
sudo smartctl -l selftest /dev/sda # resultado dos autotestes
sudo smartctl -a /dev/nvme0        # SSD NVMe
```

Atributos para olhar com atenção em HDs: `Reallocated_Sector_Ct`, `Current_Pending_Sector` e `Offline_Uncorrectable`. Valores brutos acima de zero, e crescendo, indicam disco morrendo: **não guarde dados importantes nele**.

### 🖥️ Transformando o PC recuperado em servidor caseiro Linux
1. **Instale uma distribuição de servidor** sem interface gráfica (Debian ou Ubuntu Server são ótimas escolhas para começar).
2. **Acesso remoto por SSH com chave**, desativando login por senha do root (detalhes na [trilha de Linux](01-linux-terminal.md)).
3. **IP fixo**: configure reserva DHCP no roteador ou IP estático na máquina.
4. **Firewall** (`ufw`): libere só o que usa (SSH, MQTT 1883, a porta do dashboard).
5. **Atualizações**: `sudo apt update && sudo apt upgrade` regularmente; considere `unattended-upgrades`.
6. **BIOS**: ative "Restore on AC Power Loss" (o nome varia) para o servidor religar sozinho após queda de energia; opcionalmente Wake-on-LAN.
7. **Serviços do projeto**: Mosquitto (MQTT), Python (coletor), servidor web (dashboard).
8. **Backup**: o banco de dados dos sensores deve ser copiado para outro disco ou outra máquina.
9. **Consumo**: PC antigo ligado 24 h pesa na conta de luz. Meça com um medidor de consumo de tomada e desligue o que não usa (placa de vídeo dedicada, discos extras).

> 💡 Bônus: a mesma máquina pode virar servidor de arquivos (Samba), laboratório de Docker e ambiente para compilar imagens Buildroot. Um PC velho com processador x86 compila muito mais rápido que uma Raspberry Pi.

---

## 🏁 Projeto final integrador: estação de monitoramento
O projeto que junta **todas as trilhas**:

- **Embarcados**: ESP32 + sensor DS18B20 lê a temperatura.
- **Rede/IoT**: publica via MQTT no Wi-Fi.
- **Linux**: servidor caseiro (a placa-mãe que você recuperou!) roda Mosquitto e os serviços com systemd.
- **Python**: script assina o tópico e grava no SQLite; uma pequena API entrega os dados.
- **JavaScript**: dashboard no navegador mostra o valor atual e o histórico.

```mermaid
flowchart LR
    S["Sensor DS18B20"] -->|1-Wire| E["ESP32<br/>MicroPython"]
    E -->|"Wi-Fi + MQTT<br/>casa/oficina/temperatura"| B["Mosquitto<br/>servidor Linux caseiro"]
    B -->|subscribe| C["coletor.py<br/>Python"]
    C -->|INSERT| D[("SQLite<br/>leituras.db")]
    D --> A["api.py<br/>Flask"]
    A -->|"HTTP JSON<br/>/api/leituras"| W["Dashboard<br/>HTML + JavaScript"]
```
### Passo 1 — Broker MQTT no servidor
O Mosquitto 2.x, por padrão, só aceita conexões locais. Para o laboratório, libere a rede de casa:

```bash
sudo apt install mosquitto mosquitto-clients
printf 'listener 1883\nallow_anonymous true\n' | sudo tee /etc/mosquitto/conf.d/lab.conf
sudo systemctl restart mosquitto
mosquitto_sub -h localhost -t 'casa/#' -v      # deixe rodando para ver as mensagens chegarem
```
> ⚠️ `allow_anonymous true` é só para a rede de casa durante o aprendizado. No Nível 6, troque por `password_file` e TLS.

### Passo 2 — Firmware do ESP32 (`main.py`)
```python
import network, time, json, machine
import onewire, ds18x20
from umqtt.simple import MQTTClient   # se faltar na sua build: import mip; mip.install("umqtt.simple")

SSID = "MINHA_REDE"
SENHA = "MINHA_SENHA"
BROKER = "192.168.0.50"               # IP do servidor caseiro
TOPICO = b"casa/oficina/temperatura"

def conectar_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        wlan.connect(SSID, SENHA)
        for _ in range(30):
            if wlan.isconnected():
                break
            time.sleep(0.5)
    if not wlan.isconnected():
        machine.reset()               # sem Wi-Fi: reinicia e tenta de novo

conectar_wifi()
sensor = ds18x20.DS18X20(onewire.OneWire(machine.Pin(4)))
roms = sensor.scan()

cliente = MQTTClient("esp32-oficina", BROKER, keepalive=60)
cliente.connect()

while True:
    try:
        sensor.convert_temp()
        time.sleep_ms(750)
        temperatura = sensor.read_temp(roms[0])
        payload = json.dumps({"c": round(temperatura, 2)})
        cliente.publish(TOPICO, payload)
        print("Enviado:", payload)
    except Exception as erro:
        print("Erro:", erro)
        machine.reset()
    time.sleep(10)
```
### Passo 3 — Coletor em Python (`coletor.py`, no servidor)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install paho-mqtt flask
```
```python
import json, sqlite3, time
import paho.mqtt.client as mqtt

con = sqlite3.connect("leituras.db")
con.execute("CREATE TABLE IF NOT EXISTS leituras (ts REAL, topico TEXT, valor REAL)")
con.commit()

def on_connect(client, userdata, flags, reason_code, properties):
    print("Conectado ao broker:", reason_code)
    client.subscribe("casa/+/temperatura")

def on_message(client, userdata, msg):
    try:
        dados = json.loads(msg.payload)
        con.execute("INSERT INTO leituras (ts, topico, valor) VALUES (?, ?, ?)",
                    (time.time(), msg.topic, float(dados["c"])))
        con.commit()
        print(msg.topic, dados)
    except (ValueError, KeyError) as erro:
        print("Mensagem inválida:", msg.payload, erro)

cliente = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)   # paho-mqtt 2.x
cliente.on_connect = on_connect
cliente.on_message = on_message
cliente.connect("localhost", 1883)
cliente.loop_forever()
```
### Passo 4 — API em Python (`api.py`)
```python
import sqlite3
from flask import Flask, jsonify

app = Flask(__name__, static_folder="static")

@app.get("/api/leituras")
def leituras():
    con = sqlite3.connect("leituras.db")
    linhas = con.execute(
        "SELECT ts, topico, valor FROM leituras ORDER BY ts DESC LIMIT 100"
    ).fetchall()
    con.close()
    return jsonify([{"ts": ts, "topico": t, "valor": v} for ts, t, v in linhas])

@app.get("/")
def inicio():
    return app.send_static_file("index.html")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)   # servidor de desenvolvimento; em produção use gunicorn + nginx
```
### Passo 5 — Dashboard em JavaScript (`static/index.html`)
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Estação de Monitoramento</title>
  <style>
    body { font-family: system-ui, sans-serif; background: #111; color: #eee; text-align: center; }
    #atual { font-size: 4rem; } .quente { color: #ff6b6b; } li { list-style: none; }
  </style>
</head>
<body>
  <h1>🌡️ Oficina</h1>
  <div id="atual">--</div>
  <ul id="historico"></ul>
  <script>
    async function atualizar() {
      try {
        const resposta = await fetch("/api/leituras");
        const dados = await resposta.json();
        if (dados.length === 0) return;
        const atual = document.getElementById("atual");
        atual.textContent = `${dados[0].valor.toFixed(1)} °C`;
        atual.classList.toggle("quente", dados[0].valor > 30);   // fica vermelho acima de 30 °C
        const lista = document.getElementById("historico");
        lista.innerHTML = "";
        for (const leitura of dados.slice(0, 10)) {
          const item = document.createElement("li");
          item.textContent =
            `${new Date(leitura.ts * 1000).toLocaleTimeString("pt-BR")} — ${leitura.valor.toFixed(1)} °C`;
          lista.appendChild(item);
        }
      } catch (erro) {
        console.error("Falha ao buscar dados:", erro);
      }
    }

    atualizar();
    setInterval(atualizar, 5000);   // atualiza a cada 5 segundos
  </script>
</body>
</html>
```
### Passo 6 — Deixar tudo automático
- [ ] Criar serviços systemd para `coletor.py` e `api.py` (modelo no Nível 5)
- [ ] Testar: desligar e religar o servidor e o ESP32 — tudo deve voltar sozinho
- [ ] Publicar o projeto no seu GitHub com README, foto da montagem e diagrama

### 🚀 Extensões para subir de nível
- [ ] Gráfico de histórico com Chart.js ou `<canvas>` desenhado na mão
- [ ] Vários sensores (`casa/sala/temperatura`, `casa/quarto/temperatura`) usando o curinga `+`
- [ ] Alerta no celular quando passar de um limite
- [ ] MQTT com senha e TLS; firmware reescrito em C com FreeRTOS; deep sleep para rodar a bateria
- [ ] Grafana lendo os mesmos dados
- [ ] Monitorar a temperatura do próprio servidor (via `lm-sensors`) e publicar no mesmo dashboard

---

## 🧰 Kit inicial barato
Priorize nesta ordem — e lembre que **o Wokwi substitui quase tudo no começo**:

| Fase | Itens |
|---|---|
| **Essencial** | ESP32 DevKit (Wi-Fi + Bluetooth), Raspberry Pi Pico ou Pico W, protoboard de 830 pontos, jumpers, LEDs, resistores variados, botões, potenciômetros, cabo USB **de dados** (muitos só carregam!), sensor DS18B20 à prova d'água + resistor de 4,7 kΩ |
| **Intermediário** | Arduino Uno ou Nano (clone com CH340 serve), display OLED SSD1306 I2C, BME280 ou DHT22, módulo de relé com optoacoplador, servo SG90, buzzer, conversor de nível lógico bidirecional, adaptador USB-serial (CH340/CP2102) |
| **Bancada de depuração** | Multímetro e ferro de solda (você já tem!), analisador lógico USB de 8 canais compatível com sigrok, um segundo Pico como sonda SWD, programador SPI (CH341A ou similar) com adaptador de 1,8 V |
| **Linux embarcado** | Raspberry Pi (qualquer modelo) ou Orange Pi, microSD e fonte de boa qualidade — **ou** a placa-mãe recuperada + QEMU emulando ARM |

> 💡 Dica de economia: componentes de sucata (capacitores, cristais, conectores, reguladores, ventoinhas) de placas mortas viram material de protótipo. Dessolde com calma.

---

## 📚 Recursos gratuitos
- **Simuladores no navegador:** [Wokwi](https://wokwi.com) (Arduino, ESP32, Pico, sensores, displays), [Tinkercad Circuits](https://www.tinkercad.com/circuits) (Uno e eletrônica com instrumentos virtuais), [Falstad](https://www.falstad.com/circuit/) (vê corrente e tensão circulando)
- **Microcontroladores:** [Arduino Docs](https://docs.arduino.cc), [MicroPython Docs](https://docs.micropython.org) (com referência rápida para ESP32 e RP2040), [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) (framework oficial do ESP32: FreeRTOS, OTA, segurança)
- **Raspberry Pi:** [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/) (placas, Pico, `config.txt`, device tree)
- **RTOS:** [FreeRTOS](https://www.freertos.org) (inclui livro gratuito sobre o kernel), [Zephyr Project](https://docs.zephyrproject.org)
- **Linux embarcado:** [Bootlin — materiais de treinamento](https://bootlin.com/docs/) (slides e laboratórios **gratuitos** de Linux embarcado, kernel, Buildroot e Yocto — referência mundial), [U-Boot](https://docs.u-boot.org), [Buildroot](https://buildroot.org), [Yocto Project](https://www.yoctoproject.org)
- **IoT:** [Mosquitto](https://mosquitto.org), [MQTT.org](https://mqtt.org)
- **Rust:** [The Embedded Rust Book](https://docs.rust-embedded.org/book/)
- **Ferramentas livres:** [PlatformIO](https://platformio.org) (VS Code + testes unitários), [Thonny](https://thonny.org) (grava e conversa com placas MicroPython), [sigrok/PulseView](https://sigrok.org) (analisador lógico), [Renode](https://renode.io) (emulação de placas), [KiCad](https://www.kicad.org) (esquemas e PCI — próximo passo natural para quem vem da bancada!)
- **Servidor caseiro:** [Memtest86+](https://www.memtest.org), [smartmontools](https://www.smartmontools.org)

---

## 🔚 E agora?
Você chegou ao fim da trilha que amarra tudo: o terminal virou bancada, o Python virou ferramenta, o JavaScript virou painel e o seu conhecimento de reparo virou **diferencial profissional**.

1. Publique o projeto final no seu GitHub com fotos da bancada — portfólio de embarcados com hardware real chama atenção.
2. Volte às trilhas que ficaram com lacunas: [Linux e Terminal](01-linux-terminal.md), [Python](02-python.md), [JavaScript para web](03-javascript-web.md).
3. Escolha um caminho para se aprofundar: **firmware em C/RTOS**, **Linux embarcado** ou **IoT full stack**.

👉 Volte ao [README.md](README.md) para ver o mapa completo do roteiro e escolher sua próxima missão.

> *"Quem conserta placa já entende o hardware. Quem aprende a programar para ele passa a criar os próprios projetos, não só consertar os dos outros."*
