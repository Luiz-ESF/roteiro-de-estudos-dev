<p align="center">
  <img src="banner.png" alt="Da bancada ao código: roteiro de estudos do zero ao avançadíssimo" width="600">
</p>

<h1 align="center">🛠️ ➜ 💻 Da bancada ao código</h1>

<p align="center">
  <b>Roteiro de estudos do zero ao avançadíssimo</b><br>
  Linux e terminal · Python · JavaScript para web · Sistemas embarcados<br>
  <i>100% com recursos gratuitos</i>
</p>

---

## 👋 Por que este repositório existe

Eu trabalho com assistência técnica: placa-mãe na bancada, multímetro na mão, solda, diagnóstico.
Meu objetivo é migrar para **desenvolvimento** ou **análise**, com trabalho remoto e mais qualidade de vida.

Este repositório é o meu **mapa de estudos público**. Ele serve para:

- 🧭 me guiar do **nível zero** até o **avançadíssimo**, sem pular etapas;
- 🔁 **relembrar** tópicos importantes (principalmente de Linux e terminal);
- 📣 mostrar a evolução em público, e ajudar quem está no mesmo caminho.

> 💡 **A ideia central:** quem vem da bancada já entende o hardware. Juntar isso com programação leva direto a uma das áreas mais interessantes da tecnologia: o **software embarcado**.

---

## 🗺️ O mapa

```mermaid
flowchart LR
    B["🛠️ Bancada<br/>(hardware, reparo)"] --> L["🐧 01 · Linux & Terminal"]
    L --> P["🐍 02 · Python"]
    P --> J["⚡ 03 · JavaScript Web"]
    L --> E["🔌 04 · Embarcados"]
    P --> E
    J --> E
    E --> C["🚀 Carreira:<br/>dev, analista,<br/>embarcados / IoT"]
```

| # | Trilha | Para quê | Começa em | Vai até |
|---|--------|----------|-----------|---------|
| 01 | [🐧 Linux & Terminal](01-linux-terminal.md) | Operar servidores, automatizar, entender o sistema | "Nunca abri um terminal" | Kernel, device tree, Linux embarcado |
| 02 | [🐍 Python](02-python.md) | Primeira linguagem: automação, back-end e dados | `print("Olá")` | asyncio, empacotamento, MicroPython |
| 03 | [⚡ JavaScript Web](03-javascript-web.md) | Sites, sistemas web, dashboards | Como a web funciona | React, Node, PWA, Web Serial |
| 04 | [🔌 Sistemas Embarcados](04-embarcados.md) | A trilha que costura tudo | Da bancada para o código | RTOS, depuração com JTAG, Linux embarcado |
| 🛰️ | [**Projeto BancadaCloud**](05-projeto-bancada-cloud.md) | **Meu projeto prático:** tudo isso funcionando junto | Placa-mãe recuperada na bancada | Servidor caseiro com túnel, sites, API Python, Raspberry Pi e dashboard |

---

## 🛰️ O projeto: BancadaCloud

Estudar sem praticar não fixa. Por isso estou começando um **projeto próprio**: transformar uma **placa-mãe de 3ª geração recuperada na bancada** (i3/i5, 4 GB, sem placa de vídeo, sem monitor) num **servidor caseiro**. Ele vai:

- 🌍 **hospedar sites** pela internet usando um **túnel** (Cloudflare Tunnel), sem abrir portas no roteador;
- 🐍 rodar **APIs e automações em Python**;
- 🍓 receber dados de uma **Raspberry Pi** com sensores, via **MQTT**;
- ⚡ mostrar tudo num **dashboard em JavaScript**;
- 🔁 se atualizar sozinho a cada `git push` no GitHub.

```mermaid
flowchart LR
    V["👤 Visitante"] --> CF["☁️ Cloudflare"]
    CF <==>|"🔒 túnel"| S["🖥️ Servidor caseiro<br/>(placa recuperada)"]
    PI["🍓 Raspberry Pi<br/>+ sensores"] -- "MQTT" --> S
    EU["🧑‍💻 Eu"] -- "git push" --> GH["🐙 GitHub"]
    S -- "busca atualizações" --> GH
```

👉 Os fluxogramas completos, o custo de energia e as fases estão em **[05-projeto-bancada-cloud.md](05-projeto-bancada-cloud.md)**.

---

## 🎮 Como usar (modo jogo)

1. **Faça um fork** ou acompanhe este repositório.
2. Em cada trilha, os tópicos são uma checklist `- [ ]`. Marque `- [x]` conforme for aprendendo.
3. Cada nível tem uma **🕹️ Missão**: só avance depois de cumprir a missão e passar no **✅ Checkpoint**.
4. Coloque cada missão como projeto no seu GitHub. Isso vira **portfólio**.

### Ordem sugerida

```text
Semana 1-4    🐧 Linux níveis 0-2   +   🐍 Python níveis 0-2
Semana 5-10   🐧 Linux níveis 3-4   +   🐍 Python níveis 3-4
Semana 11-18  ⚡ JavaScript níveis 0-3   (sem parar Python)
Semana 19+    🔌 Embarcados   +   níveis avançados de cada trilha
```

> ⏱️ **Ritmo realista:** 1 hora por dia vale mais que 8 horas no fim de semana. Constância ganha de intensidade.

---

## 🧠 Por que essas 3 linguagens + embarcados

| Peça | Papel no mundo real | Papel em embarcados |
|------|---------------------|---------------------|
| 🐧 **Linux / Shell** | Roda a maioria dos servidores e da nuvem | Roda em roteadores, TVs, carros, Raspberry Pi |
| 🐍 **Python** | Automação, back-end, dados, IA | Prototipagem, testes de hardware, MicroPython em microcontroladores |
| ⚡ **JavaScript** | A linguagem dos navegadores e de muitos back-ends | Painéis web de dispositivos, dashboards IoT, Web Serial/USB |
| 🔌 **C / C++ (na trilha 04)** | Base de sistemas operacionais | Firmware: o código que roda direto no chip |

**Software embarcado** é o software que mora dentro de um equipamento: maquininha de cartão, injeção eletrônica, roteador, smart TV, equipamento médico, máquina industrial. É uma área com falta de gente que entenda **as duas pontas**: o código e a placa. Quem vem da assistência técnica já tem metade do caminho.

---

## 🖥️ Laboratório de graça

Não precisa comprar nada para começar:

- 🪟 **WSL** no Windows: Linux de verdade dentro do Windows.
- ♻️ **PC ou placa-mãe velha recuperada**: vira um servidor Linux caseiro (veja a trilha 04, seção sobre reaproveitar placas).
- ☁️ **Oracle Cloud Always Free**: uma máquina virtual na nuvem sem custo. Confira os limites atuais na página oficial antes de criar a conta.
- 🔬 **Wokwi**: simulador online de ESP32, Arduino e Raspberry Pi Pico, direto no navegador.

---

## 📚 Fontes gratuitas principais

- 🎥 [Curso em Vídeo](https://www.cursoemvideo.com/): Python, JavaScript, HTML/CSS, Git (em português)
- 📖 [Documentação oficial do Python (pt-BR)](https://docs.python.org/pt-br/3/)
- 📖 [MDN Web Docs (pt-BR)](https://developer.mozilla.org/pt-BR/)
- 🐧 [Linux Journey](https://linuxjourney.com/) e [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
- 🧪 [freeCodeCamp](https://www.freecodecamp.org/) e [The Odin Project](https://www.theodinproject.com/)
- 🔌 [Wokwi](https://wokwi.com/) e [MicroPython](https://micropython.org/)

Cada trilha tem a sua própria lista completa de recursos.

---

## 📈 Meu progresso

- [ ] 🐧 Linux & Terminal
- [ ] 🐍 Python
- [ ] ⚡ JavaScript Web
- [ ] 🔌 Sistemas Embarcados
- [ ] 🖥️ Servidor caseiro no ar (placa recuperada ou Oracle Free)
- [ ] 💼 Primeira vaga em dev / análise

---

<p align="center">
  Feito com ☕, solda e muita vontade de aprender.<br>
  Se este roteiro te ajudou, deixa uma ⭐ e bora estudar junto!
</p>
