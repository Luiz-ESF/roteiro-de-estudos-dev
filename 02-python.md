# 🐍 Trilha 02 — Python: da bancada de conserto ao código que roda em qualquer lugar

> *"Quem já achou um curto numa placa com multímetro e paciência já tem o principal para programar: método, curiosidade e teimosia."*

Python serve tanto para quem quer ser **dev back-end** quanto para quem quer ser **analista de dados**. E ela também roda no **Raspberry Pi**, no **ESP32** e no **Raspberry Pi Pico**. Por isso é a espinha dorsal deste roteiro: você aprende uma vez e usa no servidor, na planilha e na placa.

📍 Você está aqui: [README](README.md) → [01 Linux/Terminal](01-linux-terminal.md) → **02 Python** → [03 JavaScript Web](03-javascript-web.md) → [04 Embarcados](04-embarcados.md)

---

## 🗺️ Mapa da trilha

```mermaid
flowchart TD
    START(["🔧 Você: técnico de bancada"]) --> N0["🐣 Nível 0 · Hello, World"]
    N0 --> N1["🧠 Nível 1 · Lógica de programação"]
    N1 --> N2["🧰 Nível 2 · Estruturas de dados e funções"]
    N2 --> N3["📂 Nível 3 · Arquivos, módulos e erros"]
    N3 --> N4["🏗️ Nível 4 · Código profissional: POO, testes, Git"]
    N4 --> N5["🤖 Nível 5 · Automação e servidor caseiro"]
    N5 --> Q{"🤔 O que te deu mais prazer até aqui?"}
    Q -->|"construir sistemas"| DEV["⚙️ Nível 6A · Caminho Dev back-end"]
    Q -->|"responder perguntas com números"| DADOS["📊 Nível 6B · Caminho Dados"]
    DEV --> N7["🚀 Nível 7 · Avançadíssimo"]
    DADOS --> N7
    N7 --> EMB["🔌 Python no hardware: MicroPython, Raspberry Pi, serial, MQTT"]
    EMB --> JOB(["💼 Portfólio pronto para a primeira vaga remota"])
```

### Como usar este roteiro

1. Faça um **fork** deste repositório e troque `- [ ]` por `- [x]` conforme avançar (é o seu "save game").
2. Cada nível tem: 🎯 objetivo, 📚 tópicos, 🐍 exemplos, 🕹️ missão, 🔌 conexão com embarcados e ✅ checkpoint.
3. **Só passe de nível com o checkpoint 100%.** Pular nível é como trocar componente sem medir: às vezes funciona, mas você não sabe por quê.
4. Cada missão vira um repositório no seu GitHub. No fim você tem um portfólio, não só um certificado.
5. Tudo aqui é **gratuito**. Ritmo sugerido: ~1h por dia; níveis 0 a 5 em cerca de 4 meses.

---

## 🐣 Nível 0 — "Hello, World"

🎯 **Objetivo:** instalar o Python do jeito certo, rodar o primeiro programa e entender variáveis e tipos.

📚 **Tópicos**
- [ ] O que é Python, interpretador e REPL (o `>>>` interativo)
- [ ] Instalação no Windows (python.org) e no Linux (gerenciador de pacotes)
- [ ] Editor: VS Code com a extensão Python, ou Thonny (ótimo para iniciantes e para MicroPython)
- [ ] Ambiente virtual (`venv`) e instalador de pacotes (`pip`)
- [ ] `print()`, `input()`, comentários com `#`
- [ ] Tipos `int`, `float`, `str`, `bool`, `None` e conversões (`int()`, `float()`, `str()`)
- [ ] Operadores `+ - * / // % **` e f-strings: `f"Total: {valor:.2f}"`

### 💻 Instalação

**Windows:** baixe em [python.org/downloads](https://www.python.org/downloads/) (o site indica a opção recomendada). No instalador clássico, **marque "Add python.exe to PATH"**. Confira no PowerShell com `py --version` ou `python --version`.

**Linux (Debian/Ubuntu, inclusive no servidor caseiro):** o Python quase sempre já vem instalado (`python3 --version`); complete com `sudo apt update && sudo apt install python3 python3-venv python3-pip`.

> ⚠️ Em distros atuais, `sudo pip install ...` é bloqueado com o erro `externally-managed-environment` (PEP 668). Não é bug: é o sistema se protegendo. **Use sempre um ambiente virtual.**

### 📦 Ambiente virtual: um "estojo" de ferramentas por projeto

```bash
python3 -m venv .venv            # Windows: py -m venv .venv
source .venv/bin/activate        # Windows (PowerShell): .venv\Scripts\Activate.ps1
pip install requests
pip freeze > requirements.txt    # lista de dependências do projeto
deactivate
```

> Se o PowerShell bloquear a ativação, rode uma vez: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

🐍 **Exemplos**
```python
# primeiro.py
print("Olá, mundo! Bem-vindo à bancada digital.")

nome = input("Qual o seu nome? ")
anos = int(input("Quantos anos de assistência técnica? "))
print(f"{nome}, com {anos} anos de bancada você já debuga hardware. Agora, software!")

tensao, pinos, modelo, ligado, defeito = 5.0, 40, "ESP32", True, None
print(type(tensao), type(pinos), type(modelo), type(ligado), type(defeito))
print(7 / 2, 7 // 2, 7 % 2, 2 ** 10)   # 3.5 3 1 1024
```

🕹️ **Missão 0 — Calculadora da Lei de Ohm**
Peça tensão (V) e resistência (Ω) e mostre a corrente em A e em mA. Depois calcule a potência dissipada (`P = V * I`) com 2 casas decimais.

🔌 **Conexão com embarcados:** o mesmo Python roda no Raspberry Pi, e uma versão enxuta dele (**MicroPython**) roda dentro de microcontroladores baratos como ESP32 e Pi Pico. O `>>>` que você viu no terminal também existe *dentro* da placa, pela porta USB.

✅ **Checkpoint**
- [ ] Rodei `python --version` (ou `py --version`) sem erro
- [ ] Criei e ativei um `venv` e instalei um pacote com `pip`
- [ ] Sei a diferença entre `/` e `//`
- [ ] Fiz a calculadora de Ohm usando f-string

---

## 🧠 Nível 1 — Lógica de programação

🎯 **Objetivo:** fazer o programa tomar decisões e repetir tarefas, o que é 80% de qualquer software.

📚 **Tópicos**
- [ ] Comparação (`== != > < >= <=`) e lógica (`and`, `or`, `not`)
- [ ] `if` / `elif` / `else` e `match` / `case` (Python 3.10+)
- [ ] Laço `for` com `range()`; laço `while`, `break` e `continue`
- [ ] Contadores, acumuladores e menus de texto em loop
- [ ] Ler erros (*traceback*) sem medo: a última linha diz o problema

🐍 **Exemplos**
```python
tensao = float(input("Tensão (V): "))
resistencia = float(input("Resistência (Ω): "))

if resistencia <= 0:
    print("Resistência precisa ser maior que zero.")
else:
    corrente = tensao / resistencia
    print(f"Corrente: {corrente:.3f} A ({corrente * 1000:.1f} mA)")
    if corrente > 1:
        print("⚠️ Corrente alta: confira a dissipação do componente!")
```
```python
status = input("Status da OS: ").strip().lower()

match status:
    case "aberta":
        print("Aguardando diagnóstico.")
    case "aguardando peça" | "em análise":
        print("Em andamento, avise o cliente do prazo.")
    case "concluída":
        print("Ligar para o cliente retirar.")
    case _:
        print("Status desconhecido.")
```
```python
# Menu em loop: o "superloop" de todo sistema interativo
total = 0.0
while True:
    print("\n1) Adicionar serviço  2) Ver total  0) Sair")
    opcao = input("> ")
    if opcao == "1":
        total += float(input("Valor do serviço: R$ "))
    elif opcao == "2":
        print(f"Total até agora: R$ {total:.2f}")
    elif opcao == "0":
        break
    else:
        print("Opção inválida.")

for ponto in range(1, 6):
    print(f"Testando ponto de medição {ponto}...")
```

🕹️ **Missão 1 — Calculadora de orçamento da assistência**
Pergunte custo das peças, horas de mão de obra e se o cliente paga à vista. Regras: hora técnica R$ 80; acima de R$ 500 ganha 5% de desconto; à vista ganha mais 5%. Repita até o usuário digitar `sair` e, no fim, mostre quantos orçamentos foram feitos e o valor médio.

🔌 **Conexão com embarcados:** todo firmware simples é um `while True:` que lê entradas, decide com `if` e aciona saídas. Esse padrão se chama **superloop**. Você acabou de escrever um.

✅ **Checkpoint**
- [ ] Sei quando usar `for` e quando usar `while`
- [ ] Fiz um menu que só fecha quando o usuário pede
- [ ] Consigo ler um traceback e achar a linha do erro

---

## 🧰 Nível 2 — Estruturas de dados e funções

🎯 **Objetivo:** organizar dados (listas, dicionários, conjuntos, tuplas) e organizar o código em funções reutilizáveis.

📚 **Tópicos**
- [ ] Strings a fundo: fatiamento `s[1:4]`, `.upper()`, `.strip()`, `.split()`, `.join()`, `.replace()`, `in`
- [ ] Listas (`append`, `remove`, `pop`, `sort`, `sorted`), tuplas e desempacotamento `x, y = (10, 20)`
- [ ] Dicionários (`.get()`, `.items()`, aninhados) e conjuntos (`|`, `&`, `-`)
- [ ] Mutável vs imutável (por que `lista2 = lista1` não copia)
- [ ] Funções: parâmetros, valor padrão, `return`, argumentos nomeados, `*args` e `**kwargs`, escopo, docstrings
- [ ] Compreensões de lista, dicionário e conjunto; `lambda`, `sorted(..., key=...)`, `enumerate`, `zip`
- [ ] Bits e bytes: `bin()`, `hex()`, `&`, `|`, `^`, `~`, `<<`, `>>`, tipo `bytes`

🐍 **Exemplos**
```python
estoque = {"capacitor 100uF": 25, "CI LM358": 4, "conector USB-C": 12, "fusível 2A": 3}

estoque["CI LM358"] -= 1
estoque["diodo 1N4007"] = 50

baixo = {peca: qtd for peca, qtd in estoque.items() if qtd < 10}
print("Repor:", baixo)

for posicao, (peca, qtd) in enumerate(sorted(estoque.items()), start=1):
    print(f"{posicao:>2}. {peca:<20} {qtd:>4} un")

placa_a = {"LM358", "NE555", "7805", "BC547"}
placa_b = {"NE555", "BC547", "TL431"}
print(placa_a & placa_b)   # peças em comum (a ordem de exibição pode variar)
```
```python
CORES = {
    "preto": 0, "marrom": 1, "vermelho": 2, "laranja": 3, "amarelo": 4,
    "verde": 5, "azul": 6, "violeta": 7, "cinza": 8, "branco": 9,
}

def valor_resistor(faixa1: str, faixa2: str, multiplicador: str) -> int:
    """Retorna o valor em ohms de um resistor de 4 faixas (sem a tolerância)."""
    return (CORES[faixa1] * 10 + CORES[faixa2]) * 10 ** CORES[multiplicador]

print(valor_resistor("marrom", "preto", "vermelho"))   # 1000
print(valor_resistor("amarelo", "violeta", "laranja"))  # 47000
```
```python
# Bits: lendo um "registrador de status" como no datasheet
STATUS = 0b1010_0011
BIT_ERRO = 1 << 7
BIT_PRONTO = 1 << 0

print(f"{STATUS:#010b}", hex(STATUS))   # 0b10100011 0xa3
if STATUS & BIT_ERRO:
    print("Bit de erro ligado!")
if STATUS & BIT_PRONTO:
    print("Dispositivo pronto.")

STATUS &= ~BIT_ERRO                      # limpa o bit 7
print(f"{STATUS:#010b}")                 # 0b00100011
```

🕹️ **Missão 2 — Inventário de peças da bancada**
Menu para cadastrar peça (nome, quantidade, preço unitário), dar baixa, buscar por parte do nome, listar ordenado por quantidade e mostrar o valor total do estoque. Use um `dict` de `dict`s e **uma função para cada operação**. Bônus: decodificador de resistor de 4 e 5 faixas.

🔌 **Conexão com embarcados:** datasheets descrevem registradores bit a bit. Saber `&`, `|`, `<<` e `hex()` é o que permite configurar um sensor I2C ou interpretar um byte que chega pela serial. Dicionários viram "tabelas de pinos" (`{"led": 2, "botao": 0}`).

✅ **Checkpoint**
- [ ] Sei escolher entre lista, tupla, dict e set
- [ ] Escrevi funções com docstring e valor padrão
- [ ] Usei uma compreensão de dicionário
- [ ] Liguei e desliguei um bit com `|=` e `&= ~`

---

## 📂 Nível 3 — Arquivos, módulos e tratamento de erros

🎯 **Objetivo:** fazer os programas lembrarem dos dados (arquivos), não quebrarem com entradas ruins (exceções) e ficarem organizados em vários arquivos (módulos).

📚 **Tópicos**
- [ ] `open()` com `with`, modos `r`, `w`, `a`, sempre com `encoding="utf-8"`
- [ ] `pathlib.Path`: caminhos que funcionam no Windows e no Linux
- [ ] JSON (`json`) e CSV (`csv`)
- [ ] `try` / `except` / `else` / `finally`, exceções específicas, `raise` e exceções personalizadas
- [ ] Módulos e pacotes: `import`, `from ... import ...`, `__init__.py`, `if __name__ == "__main__":`
- [ ] Biblioteca padrão: `datetime`, `random`, `math`, `os`, `sys`, `collections`, `itertools`
- [ ] Dinheiro com precisão: `decimal.Decimal` (por que `0.1 + 0.2 != 0.3`)

🐍 **Exemplos**
```python
# estoque.py
import json
from pathlib import Path

ARQUIVO = Path("estoque.json")

class EstoqueInsuficiente(Exception):
    """Tentativa de dar baixa em mais peças do que existem."""

def carregar() -> dict[str, int]:
    try:
        return json.loads(ARQUIVO.read_text(encoding="utf-8"))
    except FileNotFoundError:
        return {}
    except json.JSONDecodeError:
        print("Arquivo corrompido! Começando com estoque vazio.")
        return {}

def salvar(estoque: dict[str, int]) -> None:
    ARQUIVO.write_text(json.dumps(estoque, ensure_ascii=False, indent=2), encoding="utf-8")

def dar_baixa(estoque: dict[str, int], peca: str, qtd: int) -> None:
    disponivel = estoque.get(peca, 0)
    if qtd > disponivel:
        raise EstoqueInsuficiente(f"{peca}: pediu {qtd}, só há {disponivel}")
    estoque[peca] = disponivel - qtd

if __name__ == "__main__":
    estoque = carregar()
    estoque.setdefault("CI LM358", 5)
    try:
        dar_baixa(estoque, "CI LM358", 10)
    except EstoqueInsuficiente as erro:
        print("Não deu:", erro)
    finally:
        salvar(estoque)
```

🕹️ **Missão 3 — Sistema de Ordens de Serviço (OS) em linha de comando**
Cadastre OS (cliente, telefone, aparelho, defeito relatado, status, valor), salve em JSON, permita mudar o status e exporte um relatório CSV do mês. Separe em módulos: `modelos.py`, `armazenamento.py`, `main.py`. Nenhuma entrada errada pode derrubar o programa.

🔌 **Conexão com embarcados:** dispositivos de campo gravam **logs** (cartão SD, flash) e enviam CSV/JSON. E sensor desconecta, cabo solta, leitura vem corrompida: tratar exceções é o que separa um equipamento confiável de um que trava no cliente.

✅ **Checkpoint**
- [ ] Meus programas salvam e carregam dados entre execuções
- [ ] Criei uma exceção personalizada
- [ ] Separei um projeto em pelo menos 3 módulos

---

## 🏗️ Nível 4 — Código profissional: POO, testes, boas práticas e Git

🎯 **Objetivo:** escrever código que outra pessoa (ou um recrutador) consegue ler, testar e confiar. É o nível que separa "sei Python" de "posso ser contratado".

📚 **Tópicos**
- [ ] Classes, objetos, `__init__`, atributos, métodos e `@property`
- [ ] Herança, polimorfismo e classes abstratas (`abc`)
- [ ] Métodos especiais (`__str__`, `__repr__`, `__eq__`, `__len__`) e `@dataclass`
- [ ] Type hints: `list[str]`, `dict[str, int]`, `str | None`; checagem com `mypy` (opcional)
- [ ] PEP 8 e `ruff` (linter + formatador)
- [ ] Testes com `pytest`: `assert`, `pytest.raises`, fixtures, `parametrize`
- [ ] Testar sem hardware: objetos falsos (*fakes*) e `unittest.mock`
- [ ] `logging` em vez de `print` para diagnósticos
- [ ] Git (`init`, `add`, `commit`, `branch`, `merge`, `.gitignore`) e GitHub (`push`, README, Issues, Pull Requests)

🐍 **Exemplos**
```python
# modelos.py
from dataclasses import dataclass, field
from datetime import date

@dataclass
class OrdemDeServico:
    numero: int
    cliente: str
    aparelho: str
    defeito: str
    status: str = "aberta"
    pecas: list[str] = field(default_factory=list)
    aberta_em: date = field(default_factory=date.today)

    def adicionar_peca(self, peca: str) -> None:
        self.pecas.append(peca)

    def concluir(self) -> None:
        if self.status == "concluída":
            raise ValueError("OS já concluída")
        self.status = "concluída"
```
```python
# sensores.py: polimorfismo + testar sem ter a placa na mão
import random
from abc import ABC, abstractmethod

class Sensor(ABC):
    def __init__(self, nome: str) -> None:
        self.nome = nome

    @abstractmethod
    def ler(self) -> float: ...

    def __str__(self) -> str:
        return f"{self.nome}: {self.ler():.1f}"

class SensorTemperaturaFake(Sensor):
    def ler(self) -> float:
        return random.uniform(20.0, 30.0)

for sensor in [SensorTemperaturaFake("bancada 1"), SensorTemperaturaFake("bancada 2")]:
    print(sensor)
```
```python
# orcamento.py
def calcular_orcamento(pecas: float, horas: float, valor_hora: float = 80.0,
                       desconto: float = 0.0) -> float:
    if not 0 <= desconto <= 1:
        raise ValueError("desconto deve estar entre 0 e 1")
    total = (pecas + horas * valor_hora) * (1 - desconto)
    return round(total, 2)
```
```python
# test_orcamento.py  ->  rode com: pytest -v
import pytest

from orcamento import calcular_orcamento

def test_sem_desconto():
    assert calcular_orcamento(100, 2) == 260.0

def test_com_desconto():
    assert calcular_orcamento(100, 2, desconto=0.1) == 234.0

@pytest.mark.parametrize("desconto", [-0.1, 1.5])
def test_desconto_invalido(desconto):
    with pytest.raises(ValueError):
        calcular_orcamento(100, 1, desconto=desconto)
```
```bash
pip install pytest ruff
pytest -v                 # roda os testes
ruff check .              # aponta problemas
ruff format .             # formata no padrão

git init
printf ".venv/\n__pycache__/\n*.pyc\n.env\n" > .gitignore
git add .
git commit -m "feat: sistema de ordens de serviço com testes"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/sistema-os.git
git push -u origin main
```

🕹️ **Missão 4 — Refatorar o Sistema de OS como um profissional**
Transforme a Missão 3 em classes (`OrdemDeServico`, `Cliente`, `RepositorioJSON`), escreva no mínimo 10 testes com `pytest`, deixe o `ruff check` zerado, adicione `logging` e publique no GitHub com um README que tenha print do programa, como instalar e como rodar os testes.

🔌 **Conexão com embarcados:** drivers de sensores são escritos como classes (`DHT22`, `BMP280`...). Uma classe abstrata `Sensor` permite trocar o sensor real por um **fake** e testar toda a lógica no PC, sem placa. Quando a placa real entra no teste automatizado, a indústria chama de *Hardware-in-the-Loop*.

✅ **Checkpoint**
- [ ] Sei quando criar uma classe e quando bastam funções
- [ ] Tenho um projeto com testes passando e `ruff` limpo
- [ ] Uso type hints nas funções públicas
- [ ] Meu primeiro repositório está no GitHub com README

---

## 🤖 Nível 5 — Automação e servidor caseiro

🎯 **Objetivo:** usar Python para trabalhar por você: organizar arquivos, rodar comandos, conversar com a internet e vigiar um servidor 24/7.

> 🏠 **Servidor caseiro:** aquele PC ou placa-mãe velha da bancada vira servidor com Debian ou Ubuntu Server (veja a [Trilha 01](01-linux-terminal.md)). Sem hardware sobrando? A [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/) tem instâncias "Always Free" (confira os limites atuais na página oficial).

📚 **Tópicos**
- [ ] `os`, `pathlib` e `shutil`: listar, mover, copiar e renomear em massa
- [ ] `subprocess.run()`: executar comandos do sistema com segurança
- [ ] `argparse`: scripts com opções de linha de comando (`--pasta`, `--verbose`)
- [ ] Variáveis de ambiente e segredos (`os.environ`, arquivo `.env` fora do Git)
- [ ] `requests`: consumir APIs HTTP (sempre com `timeout`); raspagem leve com `beautifulsoup4`, respeitando termos de uso
- [ ] Agendamento: `cron` e timers do `systemd` (Linux), Agendador de Tarefas (Windows), biblioteca `schedule`
- [ ] Rodar scripts como serviço (`systemd`), logs com `logging` e rotação de arquivos
- [ ] Alertas: bot do Telegram ou e-mail (`smtplib`)

🐍 **Exemplos**
```python
# saude_servidor.py: verifica disco, uptime e um site
# Agende no cron a cada 15 min (crontab -e):
# */15 * * * * /home/usuario/monitor/.venv/bin/python /home/usuario/monitor/saude_servidor.py
import logging
import shutil
import subprocess

import requests

logging.basicConfig(
    filename="saude.log",
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
)

LIMITE_DISCO = 85  # porcentagem

def checar_disco(caminho: str = "/") -> None:
    uso = shutil.disk_usage(caminho)
    pct = uso.used / uso.total * 100
    nivel = logging.WARNING if pct > LIMITE_DISCO else logging.INFO
    logging.log(nivel, "Disco %s em %.1f%%", caminho, pct)

def checar_uptime() -> None:
    resultado = subprocess.run(["uptime", "-p"], capture_output=True, text=True, check=True)
    logging.info("Uptime: %s", resultado.stdout.strip())

def checar_site(url: str) -> None:
    try:
        resp = requests.get(url, timeout=10)
        resp.raise_for_status()
        logging.info("%s OK (%s)", url, resp.status_code)
    except requests.RequestException as erro:
        logging.error("%s FORA DO AR: %s", url, erro)

if __name__ == "__main__":
    checar_disco()
    checar_uptime()
    checar_site("https://www.python.org")
```

> 🛡️ Nunca use `subprocess.run(texto, shell=True)` com texto vindo do usuário: é porta aberta para injeção de comandos. Passe sempre uma **lista** de argumentos.

🕹️ **Missão 5 — "Vigia da Oficina"**
No servidor caseiro (ou VM na Oracle Cloud), crie um script que a cada 15 minutos verifica disco, memória e temperatura da CPU (em muitos Linux: `/sys/class/thermal/thermal_zone0/temp`), confere se seus serviços respondem e manda alerta no Telegram se algo passar do limite. Bônus: backup diário compactado da pasta de OS com `shutil.make_archive`.

🔌 **Conexão com embarcados:** o ecossistema de firmware é cheio de Python: o `esptool` (gravador do ESP32) e o `idf.py` do ESP-IDF são Python, o `west` do Zephyr é Python, o PlatformIO é Python e o BitBake do Yocto também. Automatizar gravação, testes de bancada e coleta de logs é tarefa diária em embarcados.

✅ **Checkpoint**
- [ ] Tenho um script rodando sozinho no cron ou systemd
- [ ] Uso `timeout` em toda requisição HTTP
- [ ] Segredos (tokens, senhas) ficam fora do código e fora do Git

---

## 🤔 Encruzilhada: Dev ou Dados?

| Se você... | Tende para |
|---|---|
| curtiu montar o menu, as classes e ver o sistema de OS funcionando | ⚙️ **Dev back-end** |
| curtiu o relatório do mês, o "quanto faturei com notebook?" | 📊 **Dados** |
| gosta de integrar sistemas e ver algo "rodando" | ⚙️ Dev |
| gosta de planilhas, gráficos e de achar padrões | 📊 Dados |
| quer trabalhar com IoT e telemetria | 🔀 os dois (a API recebe, a análise interpreta) |

> 💡 Não precisa escolher para sempre. Faça **os dois** níveis 6 em versão curta (uma semana cada) e aprofunde no que der mais vontade de continuar. **SQL** está nos dois caminhos: aprenda de qualquer jeito.

---

## ⚙️ Nível 6A — Caminho Dev back-end

🎯 **Objetivo:** construir uma API web com banco de dados, testada e rodando em servidor.

📚 **Tópicos**
- [ ] Como a web funciona: HTTP, métodos (`GET`, `POST`, `PUT`, `DELETE`), status codes, JSON
- [ ] SQL: `CREATE TABLE`, `INSERT`, `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN`, `UPDATE`, `DELETE`
- [ ] `sqlite3` da biblioteca padrão e consultas parametrizadas (`?`) contra SQL injection
- [ ] FastAPI (ou Flask): rotas, validação com Pydantic, documentação automática em `/docs`
- [ ] ORM (opcional): SQLAlchemy ou SQLModel; depois do SQLite, PostgreSQL
- [ ] Autenticação com tokens (conceito) e testes de API com `TestClient` + `pytest`
- [ ] Deploy: `uvicorn` + `systemd` + proxy reverso (Nginx ou Caddy) no servidor caseiro ou Oracle Cloud

🐍 **Exemplos**
```python
# banco.py: SQLite puro
import sqlite3

con = sqlite3.connect("oficina.db")
con.execute("""
    CREATE TABLE IF NOT EXISTS ordens (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        cliente TEXT NOT NULL,
        aparelho TEXT NOT NULL,
        status TEXT NOT NULL DEFAULT 'aberta',
        valor REAL DEFAULT 0
    )
""")

with con:  # commit automático ao sair do bloco (ou rollback se der erro)
    con.execute(
        "INSERT INTO ordens (cliente, aparelho, valor) VALUES (?, ?, ?)",
        ("Ana", "notebook", 350.0),
    )

for linha in con.execute("SELECT id, cliente, aparelho, valor FROM ordens ORDER BY valor DESC"):
    print(linha)

con.close()
```
```sql
-- Qual aparelho mais aparece na bancada e qual o ticket médio?
SELECT aparelho, COUNT(*) AS total, ROUND(AVG(valor), 2) AS ticket_medio
FROM ordens
WHERE status = 'concluída'
GROUP BY aparelho
ORDER BY total DESC;
```
```python
# main.py: API de Ordens de Serviço
# pip install "fastapi[standard]"  ->  fastapi dev main.py  ->  abra http://127.0.0.1:8000/docs
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(title="API de Ordens de Serviço")

class OrdemIn(BaseModel):
    cliente: str
    aparelho: str
    defeito: str

class Ordem(OrdemIn):
    id: int
    status: str = "aberta"

ordens: dict[int, Ordem] = {}

@app.post("/ordens", status_code=201)
def criar_ordem(ordem: OrdemIn) -> Ordem:
    nova = Ordem(id=len(ordens) + 1, **ordem.model_dump())
    ordens[nova.id] = nova
    return nova

@app.get("/ordens/{ordem_id}")
def buscar_ordem(ordem_id: int) -> Ordem:
    if ordem_id not in ordens:
        raise HTTPException(status_code=404, detail="OS não encontrada")
    return ordens[ordem_id]
```

🕹️ **Missão 6A — API da Oficina no ar**
Troque o dicionário em memória por SQLite, crie rotas para clientes, ordens e peças (`GET`, `POST`, `PUT`, `DELETE`), escreva testes e coloque a API rodando no servidor caseiro ou na Oracle Cloud. Na [Trilha 03](03-javascript-web.md) você faz o front-end que consome essa API.

🔌 **Conexão com embarcados:** dispositivos IoT precisam de um back-end para enviar leituras. Uma rota `POST /leituras` que recebe `{"sensor": "bancada1", "temperatura": 27.4}` de um ESP32 é exatamente o que você acabou de aprender.

✅ **Checkpoint**
- [ ] Escrevo `SELECT` com `WHERE`, `GROUP BY` e `JOIN`
- [ ] Sei por que nunca montar SQL com f-string
- [ ] Tenho uma API com `/docs` e testes passando, rodando fora do meu PC de estudo

---

## 📊 Nível 6B — Caminho Dados

🎯 **Objetivo:** carregar, limpar, analisar e visualizar dados para responder perguntas de negócio.

📚 **Tópicos**
- [ ] Jupyter Notebook / JupyterLab ou Google Colab (no navegador, de graça)
- [ ] NumPy: arrays e operações vetorizadas
- [ ] pandas: `DataFrame`, `read_csv`, `head`, `info`, `describe`, filtros (`df[df["valor"] > 100]`, `.loc`, `.query()`)
- [ ] Limpeza: ausentes (`isna`, `fillna`, `dropna`), duplicados, tipos e datas
- [ ] Agrupamentos: `groupby`, `agg`, `pivot_table`, `merge`
- [ ] Visualização com matplotlib e seaborn; SQL para análise + `pd.read_sql`
- [ ] Estatística básica: média, mediana, desvio padrão, correlação, outliers
- [ ] Storytelling com dados, Excel com pandas (`openpyxl`) e introdução a ML com scikit-learn

🐍 **Exemplos**
```python
# analise_oficina.ipynb (ou .py)  ->  pip install pandas matplotlib jupyter
import matplotlib.pyplot as plt
import pandas as pd

df = pd.read_csv("ordens.csv", parse_dates=["data"])
print(df.head())
df.info()
print(df.describe())

df = df.drop_duplicates()
df["valor"] = df["valor"].fillna(0)

por_aparelho = (
    df.groupby("aparelho")["valor"]
    .agg(["count", "sum", "mean"])
    .sort_values("sum", ascending=False)
)
print(por_aparelho)

df["mes"] = df["data"].dt.to_period("M")
faturamento = df.groupby("mes")["valor"].sum()

ax = faturamento.plot(kind="bar", title="Faturamento mensal da oficina")
ax.set_xlabel("Mês")
ax.set_ylabel("R$")
plt.tight_layout()
plt.savefig("faturamento.png", dpi=150)
```

🕹️ **Missão 6B — Raio-X da Assistência Técnica**
Monte um CSV com pelo menos 200 OS (pode gerar dados fictícios com `random`) e responda num notebook: qual aparelho dá mais lucro? Qual defeito é mais comum? Qual o tempo médio entre abertura e entrega? Em que mês o movimento cai? Termine com 3 recomendações para o negócio. Publique no GitHub (ele exibe `.ipynb` direto na página).

🔌 **Conexão com embarcados:** equipamentos geram **telemetria** (temperatura, tensão, vibração). Analisar esses dados com pandas permite prever falhas antes que aconteçam: é a **manutenção preditiva**, área que junta hardware e dados, perfeita para quem vem da bancada.

✅ **Checkpoint**
- [ ] Carrego, limpo e agrupo dados com pandas
- [ ] Faço gráficos com título, eixos e unidade
- [ ] Respondi perguntas reais com dados e publiquei o notebook

---

## 🚀 Nível 7 — Avançadíssimo

🎯 **Objetivo:** entender o Python por dentro, escrever código rápido, concorrente e distribuível, e levar Python para o hardware.

### 7.1 Python por dentro

- [ ] Iteradores (`__iter__` / `__next__`), geradores (`yield`) e expressões geradoras
- [ ] Decorators (com e sem parâmetros) e `functools.wraps`
- [ ] Context managers: `__enter__` / `__exit__` e `contextlib.contextmanager`
- [ ] `functools` (`lru_cache`, `partial`), `itertools`, `typing.Protocol` e genéricos
- [ ] Modelo de dados: `__slots__`, descritores, metaclasses (conceito)

```python
# Gerador: lê um log de vários GB linha por linha, sem estourar a RAM
def linhas_com_erro(caminho: str):
    with open(caminho, encoding="utf-8", errors="replace") as arq:
        for linha in arq:
            if "ERROR" in linha:
                yield linha.rstrip()

total = sum(1 for _ in linhas_com_erro("servidor.log"))
print(f"{total} erros encontrados")
```
```python
# Decorator com parâmetros: tenta de novo quando o sensor/rede falha
import functools
import time

def tentar_novamente(vezes: int = 3, espera: float = 0.5, excecoes=(Exception,)):
    def decorador(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for tentativa in range(1, vezes + 1):
                try:
                    return func(*args, **kwargs)
                except excecoes:
                    if tentativa == vezes:
                        raise
                    time.sleep(espera)
        return wrapper
    return decorador

@tentar_novamente(vezes=5, espera=1.0, excecoes=(TimeoutError,))
def ler_sensor_remoto() -> float:
    ...  # código que às vezes falha
```
```python
# Context manager: garante que algo é feito na saída, mesmo com erro
import time
from contextlib import contextmanager

@contextmanager
def cronometro(rotulo: str):
    inicio = time.perf_counter()
    try:
        yield
    finally:
        print(f"{rotulo}: {time.perf_counter() - inicio:.3f}s")

with cronometro("processar relatório"):
    sum(i * i for i in range(1_000_000))
```

### 7.2 Concorrência e paralelismo

- [ ] I/O-bound vs CPU-bound: a pergunta que decide tudo
- [ ] `threading` / `ThreadPoolExecutor` para I/O (rede, disco, serial); `multiprocessing` / `ProcessPoolExecutor` para CPU
- [ ] O **GIL**: por que threads não aceleram cálculo puro no CPython tradicional; builds *free-threaded* (experimentais na 3.13, oficialmente suportadas a partir da 3.14, ainda opcionais)
- [ ] `asyncio`: `async`/`await`, `asyncio.run`, `gather`, `TaskGroup` (3.11+); `httpx` assíncrono; rotas `async def` no FastAPI
- [ ] Filas (`queue.Queue`, `asyncio.Queue`) e o padrão produtor/consumidor

```python
# CPU-bound: usar todos os núcleos com processos
from concurrent.futures import ProcessPoolExecutor

def conta_primos(limite: int) -> int:
    return sum(
        1 for n in range(2, limite)
        if all(n % d for d in range(2, int(n ** 0.5) + 1))
    )

if __name__ == "__main__":  # obrigatório com processos (principalmente no Windows)
    with ProcessPoolExecutor() as executor:
        print(list(executor.map(conta_primos, [50_000] * 4)))
```
```python
# asyncio: vários "sensores" lidos concorrentemente numa única thread
import asyncio

async def ler_sensor(nome: str, intervalo: float) -> None:
    for i in range(3):
        await asyncio.sleep(intervalo)
        print(f"{nome}: leitura {i}")

async def main() -> None:
    async with asyncio.TaskGroup() as tg:
        tg.create_task(ler_sensor("temperatura", 1.0))
        tg.create_task(ler_sensor("umidade", 0.7))

asyncio.run(main())
```

### 7.3 Empacotamento, Docker e entrega

- [ ] Estrutura `src/`, `pyproject.toml`, versionamento semântico
- [ ] Gerar pacote com `python -m build` e publicar no PyPI (teste antes no TestPyPI)
- [ ] Ferramentas modernas: `uv`, `pipx`, `poetry` (conheça, escolha uma)
- [ ] Docker: `Dockerfile`, imagem, contêiner, volume, `docker compose` (as imagens oficiais `python` são multi-arquitetura: rodam em x86, nas instâncias ARM da Oracle Cloud e no Raspberry Pi)
- [ ] CI com GitHub Actions rodando `pytest` e `ruff`

```toml
# pyproject.toml (código em src/oficina_cli/)
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "oficina-cli"
version = "0.1.0"
description = "Gerenciador de ordens de serviço para assistências técnicas"
requires-python = ">=3.10"
dependencies = ["requests>=2.31"]

[project.scripts]
oficina = "oficina_cli.main:main"
```
```dockerfile
# Dockerfile da API do Nível 6A
# docker build -t api-oficina .  &&  docker run -d -p 8000:8000 api-oficina
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 7.4 Performance e integração com C

- [ ] Medir antes de otimizar: `python -m timeit`, `python -m cProfile -s cumtime script.py`, `py-spy`
- [ ] Estruturas certas (`set` para busca, `collections.deque` para filas) e vetorização com NumPy
- [ ] `struct`: empacotar/desempacotar bytes de protocolos binários
- [ ] `ctypes` e `cffi` para chamar C; conheça Cython, pybind11 e Rust com PyO3

```python
# struct: o pacote binário que um sensor manda pela serial/rede
import struct

# temperatura (int16, centésimos de °C), umidade (uint16, centésimos de %), bateria (uint8, %)
FORMATO = "<hHB"   # little-endian, 5 bytes

pacote = struct.pack(FORMATO, 2537, 6120, 87)
print(pacote.hex(" "), len(pacote))           # e9 09 e8 17 57 5

temp, umid, bateria = struct.unpack(FORMATO, pacote)
print(temp / 100, umid / 100, bateria)        # 25.37 61.2 87
```
```c
/* soma.c  ->  gcc -shared -fPIC -o libsoma.so soma.c   (Linux) */
int soma(int a, int b) { return a + b; }
```
```python
# chamando a função C a partir do Python
import ctypes

lib = ctypes.CDLL("./libsoma.so")
lib.soma.argtypes = (ctypes.c_int, ctypes.c_int)
lib.soma.restype = ctypes.c_int
print(lib.soma(2, 40))  # 42
```

### 7.5 🔌 Python no hardware

Aqui o passado de técnico vira **superpoder**: você já sabe soldar, medir e ler esquema. Falta só o código.

- [ ] **MicroPython**: Python 3 enxuto para microcontroladores (ESP32, ESP8266, Raspberry Pi Pico/Pico W, STM32)
- [ ] **CircuitPython**: variante da Adafruit, foco em facilidade (a placa aparece como pendrive)
- [ ] Gravar firmware: no Pico, segure **BOOTSEL**, conecte o USB e arraste o `.uf2`; no ESP32, use o `esptool` seguindo o guia oficial em micropython.org
- [ ] Ferramentas: Thonny e `mpremote` (`mpremote devs`, `mpremote repl`, `mpremote run main.py`, `mpremote cp main.py :main.py`)
- [ ] `machine.Pin`, PWM, ADC, I2C, SPI, UART; Wi-Fi com `network`; MQTT com `umqtt.simple` (instalável via `mip`)
- [ ] Simular sem placa: [Wokwi](https://wokwi.com/) roda ESP32 e Pico com MicroPython no navegador
- [ ] **Raspberry Pi** (Linux completo): GPIO com `gpiozero`; serial PC ↔ placa com `pyserial`
- [ ] **MQTT**: broker Mosquitto (`sudo apt install mosquitto mosquitto-clients`) + `paho-mqtt`
- [ ] Limites: RAM de KB, sem `pandas`, coleta de lixo, `asyncio` enxuto

```python
# MicroPython: pisca-LED (ESP32: LED onboard costuma ser o GPIO 2)
import time

from machine import Pin

led = Pin(2, Pin.OUT)          # no Pico / Pico W use: Pin("LED", Pin.OUT)

while True:                    # o superloop do Nível 1!
    led.value(not led.value())
    time.sleep(0.5)
```
```python
# CircuitPython: pisca-LED
import time

import board
import digitalio

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

while True:
    led.value = not led.value
    time.sleep(0.5)
```
```python
# Raspberry Pi: botão no GPIO 2 acende LED no GPIO 17 (gpiozero já vem no Raspberry Pi OS)
from signal import pause

from gpiozero import LED, Button

led = LED(17)
botao = Button(2)
botao.when_pressed = led.on
botao.when_released = led.off
pause()  # mantém o programa vivo esperando eventos
```
```python
# PC <-> placa pela serial: grava leituras num CSV com data/hora
# pip install pyserial   |   listar portas: python -m serial.tools.list_ports
import csv
from datetime import datetime

import serial

PORTA = "/dev/ttyUSB0"   # no Windows algo como "COM3"

with serial.Serial(PORTA, 115200, timeout=1) as placa, \
        open("leituras.csv", "a", newline="", encoding="utf-8") as arq:
    escritor = csv.writer(arq)
    while True:
        linha = placa.readline().decode(errors="ignore").strip()
        if linha:
            escritor.writerow([datetime.now().isoformat(timespec="seconds"), linha])
            arq.flush()
            print(linha)
```
```python
# Assinante MQTT no servidor (paho-mqtt 2.x)  ->  pip install paho-mqtt
# Teste publicando: mosquitto_pub -t oficina/bancada1/temperatura -m 27.4
import paho.mqtt.client as mqtt

def ao_conectar(client, userdata, flags, reason_code, properties):
    print("Conectado:", reason_code)
    client.subscribe("oficina/#")

def ao_receber(client, userdata, msg):
    print(f"{msg.topic} -> {msg.payload.decode()}")

cliente = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
cliente.on_connect = ao_conectar
cliente.on_message = ao_receber
cliente.connect("localhost", 1883)
cliente.loop_forever()
```

🕹️ **Missão 7 — "Bancada Inteligente" (o projeto-chefe)**

1. Um **ESP32 ou Pico W** com MicroPython lê temperatura e umidade da bancada (ou no Wokwi, se ainda não tiver placa) e publica via **MQTT**.
2. No **servidor caseiro / Oracle Cloud**, um assinante Python grava as leituras no **SQLite**.
3. Uma **API FastAPI** expõe `/leituras` e `/alertas`, empacotada em **Docker**.
4. Um **notebook pandas** analisa uma semana de dados e aponta os horários mais quentes.
5. Testes com `pytest` usando um sensor **fake**, CI no GitHub Actions e README com diagrama da arquitetura.

Esse projeto, sozinho, conversa com vagas de back-end, dados **e** IoT/embarcados. 🏆

🔌 **Conexão com embarcados:** este nível *é* a conexão. Python aparece em todo o ciclo de um produto embarcado: prototipagem (MicroPython), build e gravação (esptool, PlatformIO, west), testes automatizados de bancada (pyserial + pytest), gateways IoT (Raspberry Pi + MQTT) e análise de telemetria (pandas). O firmware de produção costuma ser em C/C++ (veja a [Trilha 04](04-embarcados.md)), mas Python está ao redor dele o tempo todo.

✅ **Checkpoint**
- [ ] Escrevi um gerador, um decorator e um context manager do zero
- [ ] Sei explicar o GIL e escolher entre threads, processos e asyncio
- [ ] Empacotei um projeto com `pyproject.toml` e rodei uma app em Docker
- [ ] Medi performance com `cProfile` antes de otimizar
- [ ] Pisquei um LED (real ou no Wokwi) com MicroPython
- [ ] Troquei mensagens entre placa e servidor via serial ou MQTT

---

## 💼 Projetos de portfólio por nível

| Nível | Projeto | O que ele prova para o recrutador |
|---|---|---|
| 0 | Calculadora Lei de Ohm + potência | Você sabe começar e domina o básico |
| 1 | Calculadora de orçamento com menu | Lógica e controle de fluxo |
| 2 | Inventário de peças + decodificador de resistores | Estruturas de dados e funções |
| 3 | Sistema de OS em linha de comando (JSON/CSV) | Persistência, módulos e robustez |
| 4 | Sistema de OS orientado a objetos com testes | Código limpo, testável e versionado |
| 5 | "Vigia da Oficina": monitor de servidor com alertas | Automação, Linux e operação |
| 6A | API da Oficina (FastAPI + SQLite) no ar | Back-end de verdade, em produção |
| 6B | "Raio-X da Assistência" em Jupyter | Análise e comunicação de resultados |
| 7 | "Bancada Inteligente" (IoT ponta a ponta) | Visão de sistema: hardware, back-end e dados |

**Dicas de ouro para o GitHub:** fixe (pin) seus 6 melhores repositórios no perfil; todo projeto com README (o que faz, print/GIF, como rodar, o que aprendeu); commits pequenos com mensagens claras (`feat:`, `fix:`, `docs:`); um README de perfil contando sua história, porque **"técnico de hardware que programa"** é um diferencial raro; e cada missão concluída vira um post no LinkedIn.

---

## 📚 Recursos gratuitos

**Em português 🇧🇷**

- [Documentação oficial do Python em português](https://docs.python.org/pt-br/3/) e o [Tutorial oficial](https://docs.python.org/pt-br/3/tutorial/)
- [Curso em Vídeo](https://www.cursoemvideo.com/) (Gustavo Guanabara): Python Mundos 1, 2 e 3, também no [canal do YouTube](https://www.youtube.com/@CursoemVideo). Ideal para os Níveis 0 a 3.
- **Python para Zumbis** (prof. Fernando Masanori): procure pelo nome no YouTube; clássico para iniciantes
- [Python Brasil](https://python.org.br/): comunidade, eventos e grupos locais
- [Documentação do FastAPI em português](https://fastapi.tiangolo.com/pt/) · [Livro Pro Git em português](https://git-scm.com/book/pt-br/v2)

**Em inglês (o tradutor do navegador ajuda)**

- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/): leitura online gratuita, perfeito para o Nível 5
- [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/) (Harvard)
- [Exercism, trilha Python](https://exercism.org/tracks/python): exercícios com mentoria gratuita
- [Python Tutor](https://pythontutor.com/): veja o código rodando passo a passo
- [Kaggle Learn](https://www.kaggle.com/learn): Python, pandas, visualização, SQL e ML (Nível 6B) · [SQLBolt](https://sqlbolt.com/): SQL interativo
- [freeCodeCamp](https://www.freecodecamp.org/) · [Real Python](https://realpython.com/) (muitos tutoriais gratuitos)

**Ferramentas e documentação**

- [PEP 8](https://peps.python.org/pep-0008/) · [pytest](https://docs.pytest.org/) · [Ruff](https://docs.astral.sh/ruff/) · [Python Packaging Guide](https://packaging.python.org/)
- [pandas](https://pandas.pydata.org/docs/) · [Matplotlib](https://matplotlib.org/) · [Jupyter](https://jupyter.org/) · [Google Colab](https://colab.research.google.com/)
- [Docker Docs](https://docs.docker.com/) · [SQLite](https://www.sqlite.org/)

**Hardware e embarcados**

- [MicroPython](https://micropython.org/) e sua [documentação](https://docs.micropython.org/) · [CircuitPython](https://circuitpython.org/)
- [Wokwi](https://wokwi.com/): simulador de ESP32, Pico e Arduino no navegador
- [gpiozero](https://gpiozero.readthedocs.io/) · [pySerial](https://pyserial.readthedocs.io/) · [paho-mqtt no PyPI](https://pypi.org/project/paho-mqtt/)
- [Documentação do Raspberry Pi](https://www.raspberrypi.com/documentation/) · [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/)

> 🧭 **Regras de ouro:** digite o código (não copie e cole), leia a última linha do traceback antes de pesquisar, uma missão por vez publicada no GitHub, ensine o que aprendeu, e use a bancada a seu favor: cada problema da oficina é um projeto esperando para nascer.

---

## ➡️ Próximo passo

Você já tem back-end em Python, dados no banco e talvez até uma placa mandando leituras. Falta a **cara** do sistema: telas, botões e gráficos no navegador.

👉 Siga para a **[Trilha 03 — JavaScript para Web](03-javascript-web.md)** e construa o painel web que consome a sua API da Oficina.

⬅️ Voltar para o [README](README.md) · Revisar [Linux/Terminal](01-linux-terminal.md) · Ir fundo em [Sistemas Embarcados](04-embarcados.md)
