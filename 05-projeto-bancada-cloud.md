# 🛰️ Projeto BancadaCloud: meu servidor caseiro

> **Status:** 🟡 começando agora · **Tipo:** desenvolvimento próprio · **Objetivo:** aplicar na prática tudo o que está nas trilhas deste repositório

O BancadaCloud é o projeto que dá sentido ao estudo. A ideia é pegar **hardware que ia para o lixo** (uma placa-mãe recuperada na bancada) e transformá-lo num **servidor de verdade**. Ele vai hospedar sites, rodar programas em **Python**, mostrar painéis em **JavaScript** e, mais adiante, conversar com uma **Raspberry Pi** e sensores.

Tudo sem monitor, sem placa de vídeo, e **sem abrir portas no roteador**: o acesso de fora entra por um **túnel**.

---

## 📑 Sumário

1. [A ideia em 30 segundos (para leigos)](#-a-ideia-em-30-segundos-para-leigos)
2. [O hardware](#-o-hardware)
3. [Quanto vai custar de energia](#-quanto-vai-custar-de-energia)
4. [Mapa geral: quem conversa com quem](#-mapa-geral-quem-conversa-com-quem)
5. [Como um visitante chega no meu site (o túnel)](#-como-um-visitante-chega-no-meu-site-o-túnel)
6. [Como o código sai do meu PC e vai para o ar (os pushes)](#-como-o-código-sai-do-meu-pc-e-vai-para-o-ar-os-pushes)
7. [Como eu administro o servidor de longe](#-como-eu-administro-o-servidor-de-longe)
8. [A Raspberry Pi e os sensores](#-a-raspberry-pi-e-os-sensores)
9. [Tabela de nós e conexões](#-tabela-de-nós-e-conexões)
10. [Onde entra cada linguagem](#-onde-entra-cada-linguagem)
11. [Fases do projeto](#-fases-do-projeto)
12. [Segurança](#-segurança)

---

## 🧒 A ideia em 30 segundos (para leigos)

Pense no servidor como uma **lojinha dentro de casa**.

- A **lojinha** é o computador velho recuperado, ligado 24 horas, sem tela.
- Os **produtos** são os sites e programas que eu crio.
- O **túnel** é um corredor secreto e blindado que liga a lojinha a uma **portaria na internet** (a Cloudflare). Quem quer visitar a loja fala com a portaria, e a portaria leva o visitante pelo corredor. A porta da frente da minha casa (o roteador) **continua trancada**.
- O **GitHub** é o **depósito**: eu guardo lá cada versão do que eu crio. O servidor busca as novidades no depósito sozinho.
- A **Raspberry Pi** é um **funcionário** em outro canto da casa, com sensores (temperatura, por exemplo), que manda relatórios para a lojinha.

```mermaid
flowchart LR
    V["👤 Visitante"] --> P["🏢 Portaria na internet<br/>(Cloudflare)"]
    P == "🔒 corredor blindado<br/>(túnel)" ==> L["🏠 Lojinha<br/>(servidor caseiro)"]
    D["📦 Depósito<br/>(GitHub)"] -. "novidades" .-> L
    F["🧑‍🔧 Funcionário<br/>(Raspberry Pi + sensores)"] -- "relatórios" --> L
```

---

## 🔧 O hardware

| Peça | O que eu tenho | Observação |
|------|----------------|------------|
| Placa-mãe | Intel de **3ª geração** (soquete LGA 1155) | Recuperada na bancada |
| Processador | **Core i3 ou i5 de 3ª geração** | O vídeo integrado basta: **sem placa de vídeo** |
| Memória | **4 GB** de RAM | Suficiente para um Linux sem interface gráfica + Nginx + alguns apps Python |
| Fonte | **500 W genérica** | ⚠️ Testar antes (veja abaixo) |
| Armazenamento | SSD ou HD que estiver disponível | SSD gasta menos energia e aguenta melhor 24/7 |
| Rede | **Cabo** direto no roteador | Wi-Fi em servidor dá dor de cabeça |
| Monitor / teclado | **Nenhum** depois da instalação | Tudo por acesso remoto (SSH) |

```mermaid
flowchart TB
    T["🔌 Tomada"] --> M["📟 Medidor de consumo de tomada<br/>(opcional, para medir de verdade)"]
    M --> F["⚡ Fonte ATX 500 W"]
    F -- "24 pinos + 4/8 pinos CPU" --> PM["🧩 Placa-mãe 3ª geração"]
    PM --- CPU["🧠 i3 / i5 3ª geração"]
    PM --- RAM["💾 4 GB RAM"]
    PM -- "SATA" --- SSD["🗄️ SSD / HD"]
    PM -- "cabo de rede" --> R["📶 Roteador de casa"]
```

### ✅ Checklist da bancada antes de ligar 24/7

- [ ] Inspeção visual da placa: capacitores estufados ou vazando, trilhas queimadas, oxidação.
- [ ] **Fonte:** medir as tensões com multímetro (padrão ATX, tolerância de ±5%):
  - amarelo **+12 V** (entre 11,40 e 12,60 V)
  - vermelho **+5 V** (entre 4,75 e 5,25 V)
  - laranja **+3,3 V** (entre 3,14 e 3,47 V)
- [ ] Trocar a bateria do CMOS (CR2032) e ajustar data e hora na BIOS.
- [ ] Na BIOS: ativar **"Restore on AC Power Loss → Power On"**, para o servidor ligar sozinho quando a energia voltar.
- [ ] Testar a memória com **memtest86+** (ao menos uma passada completa).
- [ ] Testar o disco com `smartctl -a` (pacote `smartmontools`).
- [ ] Limpar o cooler e trocar a pasta térmica.

> ⚠️ **Sobre a fonte genérica:** fontes baratas costumam ter **baixa eficiência com pouca carga** (gastam mais da tomada do que entregam ao PC) e às vezes têm proteções fracas. Para um servidor que fica ligado o tempo todo, vale testar com cuidado e, assim que der, trocar por uma fonte com selo 80 Plus.

---

## 💡 Quanto vai custar de energia

### O cálculo

```text
consumo mensal (kWh) = potência (W) × 24 h × 30 dias ÷ 1000
custo mensal (R$)    = consumo mensal (kWh) × tarifa (R$/kWh)
```

Um i3/i5 de 3ª geração **sem placa de vídeo e sem monitor**, quase sempre ocioso, costuma puxar entre **30 e 60 W da tomada**. Com uma fonte genérica de baixa eficiência, o valor tende a ficar mais perto do topo dessa faixa.

Para a tarifa usei **R$ 0,95 por kWh** como referência para Goiânia (Equatorial Goiás), com impostos. A ANEEL aprovou um reajuste médio de cerca de 7% que vale desde **22/10/2026**. O valor exato muda com impostos e bandeira tarifária, então **confira o "valor por kWh" na sua própria conta de luz** e refaça a conta.

| Cenário | Potência na tomada | kWh por mês | Custo/mês a R$ 0,95 |
|---------|-------------------|-------------|---------------------|
| 🟢 Otimista (SSD, tudo ocioso) | 30 W | 21,6 kWh | **≈ R$ 21** |
| 🟡 Realista | 45 W | 32,4 kWh | **≈ R$ 31** |
| 🔴 Pessimista (fonte ruim, HD, carga) | 60 W | 43,2 kWh | **≈ R$ 41** |
| 🍓 Comparação: Raspberry Pi 4/5 | 5 a 7 W | 3,6 a 5 kWh | **≈ R$ 3 a 5** |

> 💡 **Conclusão:** o PC recuperado custa **zero para montar** e algo como **R$ 20 a R$ 40 por mês** de luz. A Raspberry Pi gasta muito menos, mas custa caro para comprar. Começar com o PC é a escolha certa agora. A Pi entra depois, para sensores, ou para substituir o PC quando a conta compensar.

### Como gastar menos

- Sem placa de vídeo dedicada (já está no plano ✅).
- Preferir SSD a HD.
- Desligar na BIOS o que não for usado: som onboard, portas seriais, Wi-Fi/Bluetooth onboard.
- Ativar os estados de economia do processador na BIOS (C-states, EIST).
- No Linux, instalar o `powertop` e rodar `sudo powertop --auto-tune`.
- Medir de verdade com um **medidor de consumo de tomada**, que é barato.

---

## 🗺️ Mapa geral: quem conversa com quem

```mermaid
flowchart TB
    subgraph INTERNET["🌐 Internet"]
        VIS["👤 Visitantes<br/>(navegador)"]
        CF["☁️ Cloudflare<br/>DNS + borda + túnel"]
        GH["🐙 GitHub<br/>código + Actions"]
    end

    subgraph CASA["🏠 Minha casa (rede local)"]
        ROT["📶 Roteador<br/>(nenhuma porta aberta)"]
        subgraph SRV["🖥️ Servidor BancadaCloud (Linux, sem tela)"]
            CFD["🔒 cloudflared<br/>(ponta do túnel)"]
            NGX["🌍 Nginx<br/>(porteiro interno)"]
            SITE["📄 Sites estáticos<br/>HTML/CSS/JS"]
            API["🐍 API em Python<br/>(FastAPI)"]
            DASH["⚡ Dashboard<br/>JavaScript"]
            DB["🗃️ SQLite / PostgreSQL"]
            MQ["📡 Mosquitto<br/>(MQTT)"]
            DEP["🔁 Deploy automático<br/>(systemd timer + git)"]
        end
        PI["🍓 Raspberry Pi<br/>Python + GPIO"]
        SEN["🌡️ Sensores"]
    end

    EU["🧑‍💻 Eu<br/>(PC / celular)"]
    IA["🤖 Assistente de IA<br/>(Claude Code via SSH)"]

    VIS -- "HTTPS" --> CF
    CF <==>|"túnel criptografado<br/>(aberto de dentro para fora)"| CFD
    CFD --> NGX
    NGX --> SITE
    NGX --> API
    NGX --> DASH
    API --> DB
    DASH -- "fetch / WebSocket" --> API
    SEN --> PI
    PI -- "MQTT" --> MQ
    MQ --> API
    EU -- "git push" --> GH
    DEP -- "git fetch (a cada 5 min)" --> GH
    EU -- "SSH pela VPN" --> SRV
    IA -- "SSH com usuário limitado" --> SRV
    SRV --- ROT
    PI --- ROT
```

---

## 🚇 Como um visitante chega no meu site (o túnel)

### Por que túnel?

1. **Segurança:** não preciso abrir portas no roteador. Ninguém da internet consegue "bater na porta" da minha casa diretamente.
2. **CGNAT:** muitas operadoras no Brasil não dão um IP público de verdade para a casa. Com o túnel isso não importa.
3. **HTTPS de graça:** a Cloudflare cuida do certificado (o cadeado no navegador).

O truque: é o **meu servidor** que liga para a Cloudflare e deixa a linha aberta. Quando chega um visitante, a Cloudflare manda o pedido por essa linha que **já estava aberta de dentro para fora**.

```mermaid
sequenceDiagram
    autonumber
    participant S as 🖥️ Servidor (cloudflared)
    participant C as ☁️ Cloudflare
    participant V as 👤 Visitante
    participant N as 🌍 Nginx
    participant A as 🐍 App Python

    Note over S,C: Ao ligar, o servidor abre o túnel (saída)
    S->>C: "Oi, sou o BancadaCloud, estou disponível"
    C-->>S: Túnel estabelecido 🔒

    V->>C: GET https://meusite.com.br
    C->>S: Repassa o pedido pelo túnel
    S->>N: Entrega para o Nginx (localhost)
    alt Página estática
        N-->>S: HTML/CSS/JS
    else Rota /api
        N->>A: Encaminha para a API
        A-->>N: JSON
        N-->>S: JSON
    end
    S-->>C: Resposta pelo túnel
    C-->>V: Página carregada ✅
```

> 🔁 **Alternativa:** **WireGuard** (ou Tailscale, que usa WireGuard por baixo) cria uma rede privada entre os meus aparelhos. Uso isso para **administrar** o servidor. Para **publicar sites para qualquer pessoa**, uso o túnel da Cloudflare.

---

## 🚀 Como o código sai do meu PC e vai para o ar (os pushes)

O caminho de uma mudança, do teclado até o site no ar:

```mermaid
flowchart LR
    A["✍️ Edito o código<br/>no meu PC"] --> B["📸 git add + git commit<br/>(tiro uma 'foto' da mudança)"]
    B --> C["⬆️ git push<br/>(mando a foto pro GitHub)"]
    C --> D["🐙 GitHub guarda a versão"]
    D --> E["🧪 GitHub Actions<br/>roda os testes na nuvem"]
    E -- "❌ falhou" --> X["📧 Aviso de erro<br/>nada vai pro ar"]
    E -- "✅ passou" --> F["🏷️ Commit marcado como aprovado"]
    F --> G["🔁 Servidor verifica a cada 5 min<br/>(git fetch)"]
    G --> H["⬇️ git pull + reinicia o serviço<br/>(systemctl restart)"]
    H --> I["🌍 Site atualizado no ar"]
```

```mermaid
sequenceDiagram
    autonumber
    actor Eu as 🧑‍💻 Eu
    participant Git as 💻 Git (meu PC)
    participant GH as 🐙 GitHub
    participant CI as 🧪 Actions
    participant Srv as 🖥️ Servidor

    Eu->>Git: git commit -m "nova página"
    Eu->>Git: git push origin main
    Git->>GH: Envia os commits
    GH->>CI: Dispara o workflow
    CI-->>GH: ✅ testes passaram
    loop a cada 5 minutos
        Srv->>GH: git fetch (tem novidade?)
    end
    GH-->>Srv: Sim: novo commit aprovado
    Srv->>Srv: git pull + systemctl restart app
    Srv-->>Eu: (opcional) notificação "deploy feito"
```

**Por que o servidor _busca_ em vez de o GitHub _empurrar_?** Porque assim o GitHub nunca precisa entrar na minha casa. O servidor só faz conexões **de saída**, do mesmo jeito que o túnel. É mais simples e mais seguro.

> ⚠️ Não vou usar um **self-hosted runner** do GitHub Actions no servidor enquanto o repositório for público: um pull request de um desconhecido poderia rodar código na minha máquina.

---

## 🛰️ Como eu administro o servidor de longe

Sem monitor e sem teclado, toda a administração é remota:

```mermaid
flowchart LR
    EU["🧑‍💻 Eu<br/>(notebook / celular)"] -- "🔐 VPN WireGuard / Tailscale" --> VPN["🕸️ Rede privada"]
    IA["🤖 Claude Code<br/>(assistente de IA)"] -- "🔐 mesma VPN" --> VPN
    VPN -- "SSH com chave<br/>(sem senha)" --> SRV["🖥️ Servidor"]
    SRV --> U1["👤 usuário 'luiz'<br/>(sudo completo)"]
    SRV --> U2["🤖 usuário 'agente'<br/>(permissões limitadas)"]
```

- **Acesso só por chave SSH**, com login por senha desativado e o `root` bloqueado.
- O **assistente de IA** entra com um **usuário próprio**, com permissão só para o necessário: ver logs, reiniciar os serviços do projeto, rodar o deploy. Assim fica registrado o que ele fez e o estrago possível é pequeno.
- Nenhuma senha ou chave de API fica salva no repositório (uso arquivos `.env` fora do Git).

---

## 🍓 A Raspberry Pi e os sensores

A Raspberry Pi entra como **nó de borda**: ela fica perto do mundo físico, lê sensores com **Python** pelos pinos GPIO e manda os dados para o servidor usando **MQTT**, um protocolo leve de "publicar e assinar", muito usado em IoT.

```mermaid
sequenceDiagram
    autonumber
    participant Sen as 🌡️ Sensor (I2C / 1-Wire)
    participant Pi as 🍓 Raspberry Pi (Python)
    participant MQ as 📡 Mosquitto (servidor)
    participant API as 🐍 API Python
    participant DB as 🗃️ Banco de dados
    participant Web as ⚡ Dashboard JS

    loop a cada 30 segundos
        Pi->>Sen: Lê temperatura
        Sen-->>Pi: 27,4 °C
        Pi->>MQ: publish "casa/sala/temperatura" = 27.4
    end
    MQ->>API: Entrega a mensagem (assinante)
    API->>DB: INSERT leitura
    Web->>API: GET /api/leituras (ou WebSocket)
    API-->>Web: JSON com o histórico
    Web->>Web: Desenha o gráfico 📈
```

**Exemplo do lado da Pi** (Python, biblioteca `paho-mqtt` versão 2):

```python
import time
import paho.mqtt.client as mqtt

def ler_temperatura() -> float:
    # sensor DS18B20 via 1-Wire: o Linux expõe a leitura como arquivo
    with open("/sys/bus/w1/devices/28-xxxxxxxxxxxx/temperature") as f:
        return int(f.read()) / 1000

cliente = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
cliente.connect("bancadacloud.local", 1883)
cliente.loop_start()

while True:
    cliente.publish("casa/sala/temperatura", f"{ler_temperatura():.1f}")
    time.sleep(30)
```

> 💡 Repare: no Linux, até um **sensor** vira um **arquivo** que dá para ler com `cat`. É por isso que a trilha de Linux vem primeiro.

---

## 📋 Tabela de nós e conexões

| De → Para | Protocolo | Porta | Quem abre a conexão | Para quê |
|-----------|-----------|-------|---------------------|----------|
| Visitante → Cloudflare | HTTPS | 443 | Visitante | Acessar o site |
| Servidor (cloudflared) → Cloudflare | QUIC/HTTP2 (túnel) | 7844 (saída) | **Servidor** | Manter o túnel aberto |
| cloudflared → Nginx | HTTP | 80 (só localhost) | Servidor | Entregar o pedido |
| Nginx → API Python | HTTP | 8000 (só localhost) | Nginx | Rotas `/api` |
| Dashboard JS → API | HTTPS / WebSocket | 443 (via túnel) | Navegador | Dados em tempo real |
| Raspberry Pi → Mosquitto | MQTT | 1883 (só rede local) | Pi | Enviar leituras |
| Meu PC → GitHub | HTTPS / SSH | 443 / 22 | Eu | `git push` |
| Servidor → GitHub | HTTPS | 443 (saída) | **Servidor** | `git fetch` / deploy |
| Eu / IA → Servidor | SSH sobre WireGuard | 22 / 51820 UDP | Eu | Administração |

**Regra de ouro:** nada da internet entra por iniciativa própria. **Todas** as conexões com a internet são abertas **de dentro para fora**.

---

## 🧩 Onde entra cada linguagem

| Linguagem | Onde roda | O que faz no BancadaCloud | Trilha |
|-----------|-----------|---------------------------|--------|
| 🐧 **Shell (Bash)** | Servidor e Pi | Scripts de deploy, backup, monitoramento, cron/systemd | [01](01-linux-terminal.md) |
| 🐍 **Python** | Servidor e Pi | API (FastAPI), leitura de sensores (GPIO), automações, relatórios | [02](02-python.md) |
| ⚡ **JavaScript** | Navegador (e Node, se precisar) | Sites, dashboard com gráficos, WebSocket | [03](03-javascript-web.md) |
| 🔌 **C / MicroPython** | ESP32 / Pico (futuro) | Sensores sem fio que falam MQTT por Wi-Fi | [04](04-embarcados.md) |

---

## 🏁 Fases do projeto

```mermaid
flowchart LR
    F0["🔧 Fase 0<br/>Bancada"] --> F1["🐧 Fase 1<br/>Linux no ar"]
    F1 --> F2["🔒 Fase 2<br/>Acesso remoto seguro"]
    F2 --> F3["🌍 Fase 3<br/>Primeiro site via túnel"]
    F3 --> F4["🚀 Fase 4<br/>Deploy automático"]
    F4 --> F5["🐍 Fase 5<br/>API Python + banco"]
    F5 --> F6["🍓 Fase 6<br/>Raspberry Pi + sensores"]
    F6 --> F7["⚡ Fase 7<br/>Dashboard em tempo real"]
```

### 🔧 Fase 0: Bancada
- [ ] Testar a fonte, a memória e o disco (checklist acima)
- [ ] Configurar a BIOS (ligar sozinho, economia de energia, desligar o que não usa)
- [ ] Medir o consumo real na tomada

### 🐧 Fase 1: Linux no ar
- [ ] Instalar **Debian estável** ou **Ubuntu Server LTS** (sem interface gráfica)
- [ ] IP fixo na rede local (reserva de DHCP no roteador)
- [ ] Atualizações automáticas de segurança (`unattended-upgrades`)

### 🔒 Fase 2: Acesso remoto seguro
- [ ] SSH só com chave, sem senha e sem root
- [ ] Firewall `ufw`: negar tudo que entra, liberar só SSH pela VPN
- [ ] `fail2ban`
- [ ] VPN WireGuard ou Tailscale para administrar de fora
- [ ] Usuário `agente` com permissões limitadas para o assistente de IA

### 🌍 Fase 3: Primeiro site via túnel
- [ ] Nginx servindo uma página estática
- [ ] Conta gratuita na Cloudflare + domínio
- [ ] `cloudflared` instalado como serviço (systemd)
- [ ] Site acessível por HTTPS, sem nenhuma porta aberta no roteador ✅

### 🚀 Fase 4: Deploy automático
- [ ] Repositório do site no GitHub
- [ ] Workflow do GitHub Actions rodando testes
- [ ] `systemd timer` no servidor: `git fetch` → `git pull` → reiniciar o serviço
- [ ] Backup automático (dados + configurações) para outro disco ou para a nuvem

### 🐍 Fase 5: API Python + banco
- [ ] API em FastAPI rodando como serviço systemd
- [ ] Banco SQLite (depois PostgreSQL)
- [ ] Logs com `journalctl`, alerta quando o serviço cair

### 🍓 Fase 6: Raspberry Pi + sensores
- [ ] Mosquitto (broker MQTT) no servidor, só na rede local, com usuário e senha
- [ ] Script Python na Pi lendo sensor e publicando no MQTT
- [ ] API salvando as leituras no banco

### ⚡ Fase 7: Dashboard em tempo real
- [ ] Página em JavaScript com gráfico das leituras
- [ ] Atualização ao vivo por WebSocket
- [ ] Página de **status do servidor**: CPU, RAM, temperatura, uptime

---

## 🛡️ Segurança

- 🔑 **Nada de segredos no Git:** senhas, tokens e chaves ficam em `.env`, listados no `.gitignore`.
- 🚪 **Nenhuma porta aberta no roteador:** a entrada pública é só pelo túnel; a administração é só pela VPN.
- 🔄 **Atualizações automáticas** de segurança.
- 👤 **Um usuário para cada função** (eu, o agente de IA, os serviços), cada um com o mínimo de permissão.
- 💾 **Backup testado:** backup que nunca foi restaurado não conta.
- 🔌 **Segurança elétrica:** fonte testada, cabos firmes, nada encostando em superfície que esquenta, e servidor em local ventilado.

---

<p align="center">
  <b>Este é um projeto em andamento.</b> Vou atualizando este arquivo conforme cada fase for concluída.<br>
  ⬅️ Voltar para o <a href="README.md">README</a>
</p>
