# 🐧 Trilha 01 — Linux & Terminal: do "nunca abri um terminal" ao "converso com o kernel"

> Quem conserta placa já sabe ler esquema elétrico. Agora é hora de ler o **sistema** que roda em cima dela.

Esta é a primeira trilha do **roteiro-de-estudos-dev**. Ela parte do zero absoluto e chega ao nível de quem
sobe servidor, automatiza tarefas, fala com hardware pela serial e entende como um Linux embarcado dá boot.
Tudo com **recursos 100% gratuitos**.

**Trilhas:** [🏠 Visão geral](README.md) · **🐧 01 Linux & Terminal (você está aqui)** · [🐍 02 Python](02-python.md) ·
[🌐 03 JavaScript web](03-javascript-web.md) · [🔌 04 Embarcados](04-embarcados.md)

## 🎮 Como jogar esta trilha

- A trilha tem **7 níveis** (0 a 6). Cada nível destrava uma **insígnia**.
- Marque os itens `- [ ]` conforme for estudando (no seu fork, edite o arquivo e troque por `- [x]`).
- Cada nível termina com uma **🕹️ Missão** (desafio prático) e um **✅ Checkpoint** (prova de que pode avançar).
- **🔌 Conexão com embarcados** mostra por que aquilo importa em Raspberry Pi, Orange Pi, roteadores e afins.
- No fim, o **🏆 Projeto final**: transformar um PC velho em servidor Linux acessível de qualquer lugar.

**Regra de ouro:** digite os comandos, não copie e cole. A memória dos dedos é metade do aprendizado.

## 🗺️ Mapa da trilha

```mermaid
flowchart TD
    A["🧪 Laboratório grátis<br/>WSL · VM · Live USB · PC velho · Oracle Cloud"] --> N0
    N0["Nível 0<br/>Nunca abri um terminal"] --> N1
    N1["Nível 1<br/>Explorador de arquivos"] --> N2
    N2["Nível 2<br/>Dono da casa<br/>usuários · permissões · pacotes"] --> N3
    N3["Nível 3<br/>Encanador<br/>pipes · grep · sed · awk · processos"] --> N4
    N4["Nível 4<br/>Automatizador<br/>shell script · cron · git · Docker"] --> N5
    N5["Nível 5<br/>Sysadmin de rede<br/>systemd · logs · SSH · firewall · túneis"] --> N6
    N6["Nível 6<br/>Avançadíssimo<br/>kernel · /dev · GPIO · UART · boot · Yocto"] --> PF
    PF["🏆 Projeto final<br/>Servidor caseiro com SSH seguro"] --> PY
    PY["🐍 Próxima trilha: Python"]
    N6 -.-> EMB["🔌 Trilha 04: Embarcados"]
```

## 💾 "DOS"? Linux? Entendendo o terreno

**DOS** (Disk Operating System), principalmente o **MS-DOS**, foi o antigo sistema operacional de linha de comando
da Microsoft, dos anos 80 e 90. Não tinha janelas: tudo era digitado. O **Prompt de Comando (CMD)** do Windows
herdou muitos comandos dele (`dir`, `copy`, `del`), e o **PowerShell** é a evolução moderna.

No mundo Linux, o equivalente é o **shell**, quase sempre o **Bash** (ou o Zsh). É nele que vive o trabalho de
servidores, nuvem, DevOps e embarcados. A boa notícia: a lógica é parecida com o que você talvez já tenha visto
no CMD.

### Tabela de equivalências: Windows ↔ Linux

| Tarefa | CMD (herança do DOS) | PowerShell | Bash (Linux) |
|---|---|---|---|
| Listar arquivos | `dir` | `Get-ChildItem` (alias `ls`) | `ls -la` |
| Mudar de pasta | `cd pasta` | `Set-Location pasta` (alias `cd`) | `cd pasta` |
| Mostrar pasta atual | `cd` | `Get-Location` (alias `pwd`) | `pwd` |
| Limpar a tela | `cls` | `Clear-Host` | `clear` (ou `Ctrl+L`) |
| Copiar | `copy a b` | `Copy-Item a b` | `cp a b` |
| Mover / renomear | `move a b` / `ren a b` | `Move-Item` / `Rename-Item` | `mv a b` |
| Apagar arquivo | `del arq` | `Remove-Item arq` | `rm arq` |
| Criar pasta | `mkdir p` | `New-Item -ItemType Directory p` | `mkdir -p p` |
| Apagar pasta com conteúdo | `rmdir /s p` | `Remove-Item -Recurse p` | `rm -r p` ⚠️ |
| Ver conteúdo de arquivo | `type arq` | `Get-Content arq` | `cat arq` / `less arq` |
| Procurar texto | `findstr "x" arq` | `Select-String "x" arq` | `grep "x" arq` |
| Ver IP | `ipconfig` | `Get-NetIPAddress` | `ip a` |
| Testar conexão | `ping host` | `Test-Connection host` | `ping -c 4 host` |
| Rota até um host | `tracert host` | `Test-NetConnection host -TraceRoute` | `traceroute host` / `tracepath host` |
| Portas abertas | `netstat -ano` | `Get-NetTCPConnection` | `ss -tulpn` |
| Listar processos | `tasklist` | `Get-Process` | `ps aux` / `htop` |
| Encerrar processo | `taskkill /PID 123` | `Stop-Process -Id 123` | `kill 123` |
| Ver variável | `echo %PATH%` | `$env:Path` | `echo $PATH` |
| Definir variável | `set X=1` | `$env:X = "1"` | `export X=1` |
| Onde está o programa | `where prog` | `Get-Command prog` | `which prog` / `type prog` |
| Ajuda | `help cmd` / `cmd /?` | `Get-Help cmd` | `man cmd` / `cmd --help` |
| Info do sistema | `systeminfo` | `Get-ComputerInfo` | `uname -a` / `hostnamectl` |
| Comparar arquivos | `fc a b` | `Compare-Object` | `diff a b` |
| Permissões | `icacls` | `Get-Acl` / `Set-Acl` | `chmod` / `chown` |
| Desligar | `shutdown /s /t 0` | `Stop-Computer` | `sudo shutdown now` |

> 💡 Diferenças que pegam iniciante: no Linux **maiúsculas e minúsculas importam** (`Foto.jpg` ≠ `foto.jpg`),
> o separador de pastas é `/` (não `\`) e não existe `C:` — tudo começa na raiz `/`.

## 🧪 Laboratório grátis: onde praticar

Escolha **um** para começar. Você pode trocar depois.

| Opção | Custo | Quando usar | Observação |
|---|---|---|---|
| **WSL 2** (Windows Subsystem for Linux) | Grátis | Você usa Windows no dia a dia | No PowerShell como administrador: `wsl --install` e reinicie. Instala o Ubuntu por padrão. |
| **Máquina virtual** (VirtualBox) | Grátis | Quer um Linux "completo", com boot próprio, sem medo de quebrar | Tire **snapshots** antes de experimentos arriscados. |
| **Live USB** (Ventoy ou gravador de imagem) | Grátis | Testar Linux no hardware real sem instalar | Ventoy permite vários ISOs num pendrive só. |
| **PC / placa-mãe velha** | Grátis (reaproveitamento) | Servidor caseiro 24/7, aprender hardware + software | Perfeito para o Projeto final. |
| **Oracle Cloud Always Free** | Grátis (pede cartão para verificação) | Servidor na nuvem com IP público | Oferece VMs ARM (Ampere) e x86 pequenas no plano Always Free. Confira os limites atuais na página oficial, eles mudam. |
| **Raspberry Pi / Orange Pi** | Custo da placa | Linux embarcado de verdade, GPIO, UART | Se já tiver uma na bancada, use. |

Distribuições recomendadas para começar: **Ubuntu Server LTS** ou **Debian** (os comandos desta trilha usam `apt`).

## 🟢 Nível 0 — "Nunca abri um terminal"

**Insígnia: 🥚 Ovo de Pinguim** · **🎯 Objetivo:** Abrir o terminal sem medo, entender o que é o prompt e se movimentar pelas pastas.

### 📚 Tópicos
- [ ] Diferença entre **kernel**, **sistema operacional**, **distribuição**, **terminal** e **shell**
- [ ] Instalar seu laboratório (WSL, VM ou Live USB)
- [ ] Anatomia do prompt: `usuario@maquina:~$` (`~` = sua pasta pessoal; `$` = usuário comum; `#` = root)
- [ ] `pwd`, `ls`, `cd`, `clear`, `whoami`, `date`, `echo`
- [ ] Caminho **absoluto** (`/home/ana/docs`) vs **relativo** (`docs`, `../`, `./`)
- [ ] Autocompletar com **Tab** (aperte duas vezes para ver opções)
- [ ] Histórico: setas ↑ ↓, `history`, `Ctrl+R` (busca reversa)
- [ ] Atalhos: `Ctrl+C` (interrompe), `Ctrl+D` (sai/fim de entrada), `Ctrl+L` (limpa), `Ctrl+A`/`Ctrl+E` (início/fim da linha)
- [ ] Pedir ajuda: `man comando`, `comando --help`, `tldr comando`

### ⌨️ Comandos
```bash
whoami              # quem sou eu?
pwd                 # onde estou?
ls                  # o que tem aqui?
ls -la              # tudo, inclusive ocultos (começam com .), com detalhes
cd /                # vai para a raiz
cd ~                # volta para sua pasta pessoal (ou só "cd")
cd ..               # sobe um nível
cd -                # volta para a pasta anterior
echo "Olá, terminal!"
man ls              # manual do ls (sai com q, busca com /palavra)
```

### 🕹️ Missão — "Turista na raiz"
Entre em `/`, liste o conteúdo e visite `/etc`, `/home`, `/var/log`, `/tmp` e `/dev`. Para cada pasta, escreva
num papel (ou num `.txt` depois) o que você **acha** que ela guarda. Depois confira no Nível 1.

### 🔌 Conexão com embarcados
Muitas placas (roteadores, câmeras IP, TV boxes, Raspberry Pi sem monitor) **não têm interface gráfica**. O único
jeito de conversar com elas é pelo terminal, via SSH ou cabo serial. Quem domina o shell domina a placa.

### ✅ Checkpoint
- Consigo ir de qualquer pasta para qualquer outra usando caminho absoluto **e** relativo.
- Sei abrir o manual de um comando e sair dele.
- Uso Tab e `Ctrl+R` sem pensar.

## 🟢 Nível 1 — Explorador de arquivos

**Insígnia: 🧭 Explorador** · **🎯 Objetivo:** Criar, copiar, mover, ler e apagar arquivos com segurança e entender a organização do sistema.

### 📚 Tópicos
- [ ] Hierarquia de pastas (FHS): `/bin`, `/etc` (configurações), `/home`, `/var` (logs, dados variáveis), `/tmp`, `/usr`, `/opt`, `/dev`, `/proc`, `/sys`, `/boot`, `/mnt`, `/media`
- [ ] `mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir`
- [ ] Ler arquivos: `cat`, `less`, `head`, `tail`, `tail -f`
- [ ] Coringas (globbing): `*`, `?`, `[abc]`, `{a,b}`
- [ ] `file` (descobre o tipo real do arquivo), `stat`, `wc`
- [ ] Links: `ln -s` (simbólico) vs `ln` (hard link)
- [ ] Espaço em disco: `df -h`, `du -sh pasta`
- [ ] Busca simples: `find`, `locate` (pacote `plocate`)
- [ ] Editor **nano** (o mais fácil): salvar `Ctrl+O`, sair `Ctrl+X`, buscar `Ctrl+W`
- [ ] Editor **vim** (o que está em todo lugar): modos normal/inserção, `i`, `Esc`, `:w`, `:q`, `:wq`, `:q!`, `dd`, `yy`, `p`, `u`, `/busca`
- [ ] Rodar `vimtutor` (tutorial interativo que vem com o vim)

### ⌨️ Comandos
```bash
mkdir -p ~/lab/projetos/{site,scripts,backup}   # cria várias pastas de uma vez
cd ~/lab
touch notas.txt                                 # cria arquivo vazio
echo "primeira linha" > notas.txt               # escreve (sobrescreve!)
echo "segunda linha" >> notas.txt               # acrescenta no final
cat notas.txt
cp notas.txt projetos/backup/notas-$(date +%F).txt
mv notas.txt anotacoes.txt                      # renomeia
ls projetos/*/                                  # coringa
file /bin/ls                                    # "ELF 64-bit ..." -> binário executável
tail -n 20 /var/log/syslog                      # últimas 20 linhas (em algumas distros: journalctl)
du -sh ~/lab
df -h
ln -s ~/lab/projetos/site ~/site                # atalho (link simbólico)
find ~/lab -name "*.txt"
```

> ⚠️ **Cuidado com `rm`:** no Linux **não existe lixeira** no terminal. `rm -r pasta` apaga tudo dentro, sem volta.
> Nunca rode `rm -rf` com variáveis vazias ou caminhos que você não conferiu (ex.: `rm -rf $PASTA/` com `PASTA`
> vazia vira `rm -rf /`). Use `rm -ri` (pergunta antes) enquanto estiver aprendendo e sempre rode `ls` no mesmo
> caminho antes.

### 🕹️ Missão — "Organizador de bancada"
Crie a pasta `~/lab/bancada` com 30 arquivos falsos usando `touch os-{001..030}.txt`. Depois:
1. Crie as pastas `pendentes`, `prontas` e `entregues`.
2. Mova as OS 001 a 010 para `entregues`, 011 a 020 para `prontas` e o resto para `pendentes` (use coringas ou chaves).
3. Abra uma delas no **nano** e escreva um laudo fictício; abra outra no **vim** e faça o mesmo.

### 🔌 Conexão com embarcados
Em Linux embarcado, **tudo é arquivo**: configurações em `/etc`, logs em `/var/log`, hardware em `/dev` e `/sys`.
Em muitas placas e roteadores (OpenWrt, BusyBox), o único editor disponível é o **vi**. Saber sair do vim
(`Esc` e `:q!`) já salvou muita gente.

### ✅ Checkpoint
- Explico para que serve `/etc`, `/var/log`, `/dev` e `/home`.
- Edito um arquivo no vim e saio salvando sem consultar nada.
- Sei a diferença entre `>` e `>>`.

## 🟡 Nível 2 — Dono da casa: usuários, permissões e pacotes

**Insígnia: 🔑 Chaveiro** · **🎯 Objetivo:** Entender quem pode fazer o quê no sistema e instalar/remover programas do jeito certo.

### 📚 Tópicos
- [ ] Usuário **root** vs usuário comum; por que usar `sudo` em vez de logar como root
- [ ] Arquivos `/etc/passwd`, `/etc/group` (e por que `/etc/shadow` só root lê)
- [ ] `id`, `groups`, `sudo adduser`, `sudo usermod -aG grupo usuario`, `sudo passwd`, `su -`
- [ ] Ler permissões: `-rwxr-xr--` = tipo + dono + grupo + outros
- [ ] `chmod` simbólico (`u+x`, `go-w`) e octal (`755`, `644`, `600`)
- [ ] `chown usuario:grupo arquivo`
- [ ] Permissões especiais (visão geral): SUID, SGID, sticky bit (`/tmp`)
- [ ] `umask`
- [ ] Gerenciador de pacotes **apt**: `update`, `upgrade`, `install`, `remove`, `purge`, `autoremove`, `search`, `show`
- [ ] `dpkg -l`, `apt list --installed`
- [ ] Onde ficam os repositórios: `/etc/apt/sources.list` e `/etc/apt/sources.list.d/`
- [ ] Noções de `snap`/`flatpak` (existem, mas em servidor prefira `apt`)

### ⌨️ Comandos
```bash
id                                   # meu usuário, UID e grupos
ls -l /etc/passwd /etc/shadow        # compare as permissões
sudo adduser tecnico                 # cria usuário (Debian/Ubuntu, interativo)
sudo usermod -aG sudo tecnico        # coloca no grupo sudo (-a é essencial: sem ele, remove dos outros grupos!)
touch script.sh
chmod u+x script.sh                  # dono pode executar
chmod 640 relatorio.txt              # rw- r-- ---
chmod 600 ~/.ssh/id_ed25519          # chave privada: só o dono lê
sudo chown tecnico:tecnico /srv/site
sudo apt update                      # atualiza a LISTA de pacotes
sudo apt upgrade                     # atualiza os pacotes instalados
sudo apt install htop tree curl git tldr
apt show htop                        # detalhes de um pacote
sudo apt remove --purge pacote       # remove com configurações
sudo apt autoremove                  # limpa dependências órfãs
```

**Octal de bolso:** `r=4`, `w=2`, `x=1`, somados por dono/grupo/outros. `755` = `rwxr-xr-x` (scripts e pastas),
`644` = `rw-r--r--` (arquivos comuns), `600` = `rw-------` (segredos, chaves).

> ⚠️ `chmod -R 777` "resolve" erro de permissão do pior jeito possível: deixa qualquer usuário alterar tudo.
> Descubra **quem** precisa de acesso e dê só isso.

### 🕹️ Missão — "Oficina com dois técnicos"
1. Crie os usuários `joao` e `maria` e o grupo `oficina` (`sudo groupadd oficina`).
2. Crie `/srv/oficina` onde os dois do grupo leem e escrevem, mas outros usuários não veem nada.
3. Teste com `sudo -u joao touch /srv/oficina/teste` e `sudo -u nobody ls /srv/oficina` (deve falhar).
4. Instale `cowsay` e `sl` só por diversão, depois remova com `purge` e `autoremove`.

### 🔌 Conexão com embarcados
Acessar hardware em `/dev` depende de permissão de grupo: porta serial (`dialout`), GPIO (`gpio`, em algumas
distros), I2C (`i2c`), vídeo (`video`). O famoso "Permission denied" ao abrir `/dev/ttyUSB0` se resolve
colocando o usuário no grupo certo, **não** com `chmod 777`.

### ✅ Checkpoint
- Leio `-rwxr-x---` e digo exatamente quem pode o quê.
- Sei por que o `-a` em `usermod -aG` é importante.
- Instalo, atualizo e removo pacotes sem consultar.

## 🟡 Nível 3 — Encanador: redirecionamento, pipes, filtros e processos

**Insígnia: 🔧 Encanador de Dados** · **🎯 Objetivo:** Combinar comandos pequenos para resolver problemas grandes (a filosofia Unix) e controlar processos.

### 📚 Tópicos
- [ ] Fluxos: **stdin (0)**, **stdout (1)**, **stderr (2)**
- [ ] Redirecionamento: `>`, `>>`, `<`, `2>`, `2>&1`, `&>`, `/dev/null`
- [ ] Pipe `|` e `tee`
- [ ] Filtros: `sort`, `uniq -c`, `wc -l`, `cut`, `tr`, `head`, `tail`
- [ ] **grep**: `-i`, `-r`, `-n`, `-v`, `-E`, `-o`, `-c`
- [ ] Expressões regulares básicas: `^`, `$`, `.`, `*`, `+`, `[0-9]`, `\b`
- [ ] **sed**: substituir (`s/a/b/g`), apagar linhas, editar no lugar com backup (`-i.bak`)
- [ ] **awk**: colunas (`$1`, `$NF`), separador (`-F`), condições, somas
- [ ] **find** avançado: `-type`, `-size`, `-mtime`, `-exec`, combinado com `xargs`
- [ ] Compactação: `tar -czf`, `tar -xzf`, `zip`/`unzip`, `gzip`
- [ ] Processos: `ps aux`, `top`, `htop`, `pgrep`, `pidof`
- [ ] Sinais: `SIGTERM (15)`, `SIGKILL (9)`, `SIGHUP (1)`, `SIGINT (2, o Ctrl+C)`; `kill`, `killall`, `pkill`
- [ ] Jobs: `&`, `Ctrl+Z`, `jobs`, `bg`, `fg`, `nohup`
- [ ] Prioridade: `nice`, `renice`
- [ ] Sessões que sobrevivem à desconexão: `tmux` (ou `screen`)

### ⌨️ Comandos
```bash
ls /naoexiste 2> erros.txt               # só o erro vai para o arquivo
comando > saida.log 2>&1                 # saída e erro no mesmo arquivo
find / -name "*.conf" 2>/dev/null        # joga os erros de permissão fora
# Top 5 comandos que você mais usa
history | awk '{print $2}' | sort | uniq -c | sort -rn | head -5
# Quantos usuários "humanos" (UID >= 1000) existem?
awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' /etc/passwd
grep -rn "PermitRootLogin" /etc/ssh/      # procura recursivamente com número da linha
grep -v "^#" /etc/ssh/sshd_config | grep -v "^$"   # config sem comentários e sem linhas vazias
sed 's/http:/https:/g' links.txt          # mostra o resultado (não altera)
sed -i.bak 's/http:/https:/g' links.txt   # altera e guarda links.txt.bak
# Arquivos .log com mais de 7 dias: PRIMEIRO liste, DEPOIS apague
find ~/lab -name "*.log" -mtime +7 -print
find ~/lab -name "*.log" -mtime +7 -delete      # ⚠️ só depois de conferir a lista acima
tar -czf backup-lab-$(date +%F).tar.gz ~/lab   # compacta
tar -tzf backup-lab-*.tar.gz | head            # lista o conteúdo sem extrair
sleep 300 &                  # roda em segundo plano
jobs
kill %1                      # mata o job 1
pgrep -a sleep
kill -15 1234                # pede educadamente para encerrar (SIGTERM)
kill -9 1234                 # força (SIGKILL) — último recurso: o processo não consegue limpar nada
tmux new -s estudo           # sessão; desanexa com Ctrl+B depois D; volta com: tmux attach -t estudo
```

### 🕹️ Missão — "Detetive de logs"
Baixe um log de exemplo (ou use o seu: `journalctl -u ssh --no-pager > ssh.log`, no WSL pode estar vazio) e
responda **só com pipes**:
1. Quantas linhas contêm "Failed password"?
2. Quais os 10 IPs que mais erraram a senha? (dica: `grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+'`)
3. Gere um arquivo `relatorio.txt` com o resultado, usando `tee` para ver na tela ao mesmo tempo.

### 🔌 Conexão com embarcados
Placas com pouca memória não rodam IDEs pesadas: o diagnóstico é feito com `grep`, `tail -f` e `dmesg` direto
no aparelho. E entender sinais é essencial: um daemon embarcado bem feito trata `SIGTERM` para salvar estado
antes de desligar, e muitos recarregam a configuração com `SIGHUP` sem reiniciar.

### ✅ Checkpoint
- Monto um pipe de 4+ comandos sem consultar.
- Sei a diferença entre `kill -15` e `kill -9` e quando usar cada um.
- Uso `sed -i` sempre com backup ou depois de testar sem `-i`.

## 🟠 Nível 4 — Automatizador: shell script, cron, git e Docker

**Insígnia: 🤖 Automatizador** · **🎯 Objetivo:** Transformar tarefas repetitivas em scripts, agendá-las, versionar tudo com git e rodar serviços em contêineres.

### 📚 Tópicos
- [ ] Shebang `#!/usr/bin/env bash` e `chmod +x`
- [ ] `set -euo pipefail` (para o script não seguir em frente depois de um erro)
- [ ] Variáveis, aspas (`"$VAR"` sempre entre aspas!), `$(comando)`, `$?`, `$1 $2 $@ $#`
- [ ] `if`, `[[ ]]`, testes de arquivo (`-f`, `-d`, `-x`), comparações (`-eq`, `-gt`, `==`)
- [ ] `for`, `while`, `case`
- [ ] Funções, `local`, `return`
- [ ] `read` (entrada do usuário), `exit` com códigos
- [ ] Validar scripts com **ShellCheck**
- [ ] Variáveis de ambiente, `~/.bashrc`, `alias`, `PATH`
- [ ] **cron**: `crontab -e`, formato `min hora dia mês dia-da-semana`, redirecionar saída para log
- [ ] **git** no terminal: `init`, `clone`, `status`, `add`, `commit`, `log --oneline`, `branch`, `switch`, `merge`, `remote`, `push`, `pull`, `.gitignore`
- [ ] **Docker** básico: imagem vs contêiner, `run`, `ps`, `logs`, `exec`, `stop`, `rm`, volumes, portas, `docker compose`

### ⌨️ Script de exemplo — backup com rotação
```bash
#!/usr/bin/env bash
# backup.sh — compacta uma pasta e mantém só os N backups mais recentes
set -euo pipefail

ORIGEM="${1:-$HOME/lab}"          # 1º argumento ou ~/lab
DESTINO="${2:-$HOME/backups}"     # 2º argumento ou ~/backups
MANTER=7

log() {
  local nivel="$1"; shift
  echo "$(date '+%F %T') [$nivel] $*"
}

for cmd in tar find du; do                     # confere se as ferramentas existem
  command -v "$cmd" > /dev/null || { log ERRO "Comando ausente: $cmd"; exit 1; }
done

if [[ ! -d "$ORIGEM" ]]; then
  log ERRO "Pasta de origem não existe: $ORIGEM"
  exit 1
fi

mkdir -p "$DESTINO"
ARQUIVO="$DESTINO/backup-$(basename "$ORIGEM")-$(date +%F_%H%M).tar.gz"
tar -czf "$ARQUIVO" -C "$(dirname "$ORIGEM")" "$(basename "$ORIGEM")"
log INFO "Backup criado: $ARQUIVO ($(du -h "$ARQUIVO" | cut -f1))"

# Rotação: ordena do mais novo ao mais antigo e apaga do (MANTER+1)º em diante
find "$DESTINO" -maxdepth 1 -name 'backup-*.tar.gz' -printf '%T@ %p\n' \
  | sort -rn | tail -n +"$((MANTER + 1))" | cut -d' ' -f2- \
  | while IFS= read -r antigo; do
      rm -- "$antigo"
      log INFO "Removido backup antigo: $antigo"
    done
```

```bash
chmod +x backup.sh
./backup.sh ~/lab ~/backups
shellcheck backup.sh          # sudo apt install shellcheck — ele vai sugerir melhorias, leia todas!
```

### ⌨️ Agendando com cron
```bash
crontab -e
# min hora dia mês dia_semana  comando
  30  2    *   *   *          /home/tecnico/backup.sh >> /home/tecnico/backup.log 2>&1
# => todo dia às 02:30. Teste expressões em: crontab.guru
crontab -l                    # lista seus agendamentos
```

### ⌨️ Git no terminal
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
git config --global init.defaultBranch main
mkdir meus-scripts && cd meus-scripts && git init
cp ~/backup.sh . && git add backup.sh && git commit -m "Adiciona script de backup com rotação"
git log --oneline
git switch -c melhoria-log     # nova branch; edite e depois: git commit -am "Melhora log"
git switch main && git merge melhoria-log
git remote add origin git@github.com:SEU-USUARIO/meus-scripts.git   # repositório criado antes no GitHub
git push -u origin main
```

### ⌨️ Docker básico
```bash
# Instalação simples pelo repositório da distro (o site do Docker tem o método oficial mais atualizado)
sudo apt install docker.io docker-compose-v2   # no Debian o compose pode se chamar docker-compose
sudo docker run hello-world
sudo docker run -d --name site -p 8080:80 -v "$PWD/site:/usr/share/nginx/html:ro" nginx:alpine
sudo docker ps
sudo docker logs -f site
sudo docker exec -it site sh    # "entra" no contêiner
sudo docker stop site && sudo docker rm site
```

> ⚠️ Colocar seu usuário no grupo `docker` (para não digitar `sudo`) equivale a dar **acesso root**. Em servidor
> exposto, avalie bem.
>
> ⚠️ Portas publicadas com `-p` pelo Docker **passam por cima das regras do ufw** (o Docker escreve direto no
> iptables). Se o serviço é só local, publique em `-p 127.0.0.1:8080:80`.

### 🕹️ Missão — "Robô da bancada"
Escreva `relatorio-maquina.sh` que, ao rodar, gera um arquivo `relatorio-AAAA-MM-DD.txt` com: hostname, uptime,
uso de disco (`df -h /`), memória (`free -h`), temperatura (se existir `/sys/class/thermal/thermal_zone0/temp`)
e os 5 processos que mais usam memória. Passe no ShellCheck sem avisos, versione no git, agende no cron a
cada hora e publique no seu GitHub.

### 🔌 Conexão com embarcados
Placas embarcadas costumam ter **BusyBox** com `sh` (não Bash): scripts portáveis POSIX valem ouro. Scripts de
inicialização, atualização de firmware em campo, coleta de telemetria e testes de fábrica (sim, a linha de
produção testa placas com scripts de shell!) são o dia a dia. E Docker é usado para criar **ambientes de build
reproduzíveis** para compilar firmware, para que todo mundo use exatamente o mesmo toolchain.

### ✅ Checkpoint
- Escrevo um script com argumentos, `if`, `for` e função, e o ShellCheck não reclama.
- Leio uma linha de crontab e digo quando ela roda.
- Faço commit, branch, merge e push pelo terminal.
- Subo um contêiner nginx servindo uma página minha.

## 🔴 Nível 5 — Sysadmin de rede: serviços, logs, SSH, firewall e túneis

**Insígnia: 🛡️ Guardião do Servidor** · **🎯 Objetivo:** Administrar um servidor de verdade: serviços, logs, rede, acesso remoto seguro e proteção contra ataques.

### 📚 Tópicos — serviços e logs
- [ ] O que é o **systemd** (PID 1) e o que é uma *unit*
- [ ] `systemctl status|start|stop|restart|reload|enable|disable|is-enabled`
- [ ] Criar seu próprio serviço (`/etc/systemd/system/*.service`) e `daemon-reload`
- [ ] **systemd timers** como alternativa moderna ao cron (visão geral)
- [ ] **journalctl**: `-u serviço`, `-f`, `-b`, `-p err`, `--since`, `--disk-usage`
- [ ] `dmesg` (mensagens do kernel), logs clássicos em `/var/log/`

### 📚 Tópicos — redes
- [ ] IP, máscara/CIDR (`/24`), gateway, DNS, porta, TCP vs UDP
- [ ] `ip a`, `ip r`, `ip link`, `ping`, `tracepath`, `dig`/`nslookup` (pacote `dnsutils` ou `bind9-dnsutils`)
- [ ] `ss -tulpn` (quem está escutando em qual porta)
- [ ] `curl -I`, `curl -v`, `wget`
- [ ] **SSH**: conectar, chaves `ed25519`, `ssh-copy-id`, `~/.ssh/config`, `scp`, `rsync`, túnel local `-L`
- [ ] Configuração de rede no Ubuntu Server com **netplan** (IP fixo)

### 📚 Tópicos — segurança e acesso remoto
- [ ] Firewall com **ufw** (por baixo: **iptables/nftables**)
- [ ] Hardening do SSH: sem senha, sem root
- [ ] **fail2ban** (bloqueia IP após tentativas falhas)
- [ ] Atualizações automáticas de segurança: `unattended-upgrades`
- [ ] Princípio do menor privilégio: usuário comum + `sudo`, serviços com usuário próprio
- [ ] Túneis e VPN: **WireGuard**, **Tailscale** (baseado em WireGuard, plano pessoal grátis), **Cloudflare Tunnel**
- [ ] Por que **não** abrir a porta 22 do roteador para a internet se você pode usar VPN/túnel

### ⌨️ Serviço próprio com systemd
```bash
sudo mkdir -p /srv/site && echo "<h1>Servidor da bancada</h1>" | sudo tee /srv/site/index.html
sudo useradd --system --no-create-home --shell /usr/sbin/nologin siteuser
sudo nano /etc/systemd/system/site.service
```
```ini
[Unit]
Description=Site estático de teste
After=network-online.target
Wants=network-online.target
[Service]
User=siteuser
ExecStart=/usr/bin/python3 -m http.server 8080 --directory /srv/site
Restart=on-failure
[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now site     # habilita no boot e já inicia
systemctl status site
journalctl -u site -f                # acompanha o log ao vivo
curl -I http://localhost:8080
```

### ⌨️ Rede e SSH
```bash
ip -br a                           # IPs de forma resumida
ip r                               # rotas (a "default" é o gateway)
ss -tulpn                          # portas escutando (sudo para ver os processos)
ping -c 4 1.1.1.1                  # tem internet?
ping -c 4 google.com               # tem DNS?
curl -I https://example.com
# No SEU computador (Linux, macOS ou PowerShell do Windows):
ssh-keygen -t ed25519 -C "notebook-bancada"     # gera par de chaves (defina uma senha para a chave!)
ssh-copy-id tecnico@192.168.0.50                # Linux/macOS: copia a chave pública para o servidor
# No PowerShell do Windows (não tem ssh-copy-id):
# type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh tecnico@192.168.0.50 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
ssh tecnico@192.168.0.50
scp relatorio.txt tecnico@192.168.0.50:/home/tecnico/
rsync -avz --progress ~/lab/ tecnico@192.168.0.50:/home/tecnico/lab/
ssh -L 8080:localhost:8080 tecnico@192.168.0.50  # acessa a porta 8080 do servidor em http://localhost:8080
```

Arquivo `~/.ssh/config` no seu computador (atalhos):
```
Host bancada
    HostName 192.168.0.50
    User tecnico
    IdentityFile ~/.ssh/id_ed25519
```
Agora basta `ssh bancada`.

### ⌨️ Hardening do SSH (faça na ordem!)
```bash
# 1) Confirme que você ENTRA com chave antes de desligar a senha.
# 2) Edite a configuração:
sudo nano /etc/ssh/sshd_config
#    PermitRootLogin no
#    PasswordAuthentication no
#    PubkeyAuthentication yes
# Atenção: arquivos em /etc/ssh/sshd_config.d/ podem sobrescrever (ex.: 50-cloud-init.conf com
# "PasswordAuthentication yes"). Confira:
grep -ri "PasswordAuthentication" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
sudo sshd -t                       # testa a sintaxe; sem saída = OK
sudo systemctl restart ssh         # no Debian/Ubuntu o serviço chama "ssh"; em outras distros, "sshd"
# 3) NÃO feche a sessão atual. Abra OUTRO terminal e teste o login. Só feche se funcionar.
```

### ⌨️ Firewall, fail2ban e atualizações
```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH             # ⚠️ libere o SSH ANTES de ativar, ou você se tranca para fora
sudo ufw enable
sudo ufw status verbose
sudo iptables -L -n -v             # ver as regras "de verdade" (nftables: sudo nft list ruleset)
sudo apt install fail2ban
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[sshd]
enabled  = true
backend  = systemd
maxretry = 5
bantime  = 1h
EOF
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

> ☁️ **Oracle Cloud:** além do firewall da VM, existe o firewall da nuvem (*Security List* / *Network Security Group*
> da VCN). A porta precisa estar liberada **nos dois**. As imagens Ubuntu da Oracle já vêm com regras de iptables
> próprias; leia a documentação antes de misturar com ufw para não se trancar fora.

### ⌨️ Túneis: acessar sem abrir porta no roteador
```bash
# WireGuard: gerar chaves (a configuração completa de servidor/cliente está no quickstart oficial)
sudo apt install wireguard
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
# Cloudflare Tunnel "rápido" (sem conta, URL temporária *.trycloudflare.com) para testar um serviço local:
cloudflared tunnel --url http://localhost:8080
# Para uso permanente você precisa de uma conta Cloudflare e um domínio: cloudflared tunnel login / create / route
# Tailscale: instale pelo site oficial, rode "sudo tailscale up" e acesse a máquina pelo IP 100.x.y.z
```

### 🕹️ Missão — "Fortaleza"
Na sua VM (ou na Oracle Cloud): crie um usuário não-root com sudo, configure login **só por chave**, ative ufw
liberando apenas SSH, instale fail2ban, crie o serviço `site.service` e acesse a página **do seu computador** via
túnel SSH (`-L`). Prove que o login por senha foi recusado: `ssh -o PubkeyAuthentication=no tecnico@IP` deve falhar.

### 🔌 Conexão com embarcados
Dispositivos IoT são alvo número 1 de botnets (a Mirai infectou milhares de câmeras e roteadores usando
**senhas padrão** via telnet). Desligar senha, trocar credenciais de fábrica, fechar portas e atualizar é
responsabilidade de quem desenvolve o firmware. E `systemd` roda em muitos Linux embarcados: o serviço da sua
aplicação na placa será um `.service` como o deste nível.

### ✅ Checkpoint
- Crio e depuro um serviço systemd lendo o `journalctl`.
- Descubro com `ss` qual programa está usando uma porta.
- Configuro SSH só com chave sem me trancar para fora.
- Explico por que um túnel/VPN é mais seguro que abrir portas no roteador.

## 🟣 Nível 6 — Avançadíssimo: kernel, hardware e Linux embarcado

**Insígnia: 🧬 Encantador de Kernel** · **🎯 Objetivo:** Enxergar o Linux de dentro: kernel, módulos, dispositivos, GPIO, serial, device tree, compilação cruzada,
construção de sistemas embarcados, processo de boot e análise de performance.

### 📚 Tópicos — kernel e dispositivos
- [ ] O kernel: `uname -r`, versões, kernel monolítico com **módulos**
- [ ] Módulos: `lsmod`, `modinfo`, `modprobe`, `modprobe -r`, `/etc/modules-load.d/`
- [ ] `/proc` (processos e kernel em tempo real) e `/sys` (dispositivos e drivers, *sysfs*)
- [ ] `/dev`: dispositivos de bloco (`sda`, `nvme0n1`, `mmcblk0`) e de caractere (`ttyUSB0`, `i2c-1`, `gpiochip0`)
- [ ] **udev**: regras em `/etc/udev/rules.d/` e `udevadm monitor`
- [ ] Inspeção de hardware: `lspci`, `lsusb`, `lsblk`, `dmesg -w`, `sudo smartctl -a /dev/sda`
- [ ] Discos: partições (`fdisk`/`parted`), sistemas de arquivos (`mkfs.ext4`), `mount`, `/etc/fstab`, `blkid`

### 📚 Tópicos — hardware embarcado
- [ ] **GPIO** com **libgpiod** (`gpiodetect`, `gpioinfo`, `gpioget`, `gpioset`, `gpiomon`); a antiga interface `/sys/class/gpio` está obsoleta
- [ ] **I2C** com `i2c-tools` (`i2cdetect`, `i2cget`) e SPI (visão geral)
- [ ] **UART/serial**: `/dev/ttyUSB0`, `/dev/ttyACM0`, `/dev/ttyS0`, baud rate, `screen`, `minicom`, `picocom`
- [ ] **Device tree**: `.dts` (fonte), `.dtb` (binário), *overlays*, `dtc`
- [ ] **Compilação cruzada**: toolchain `aarch64-linux-gnu-gcc` / `arm-linux-gnueabihf-gcc`, `file`, `qemu-user`
- [ ] **Buildroot** (simples, gera imagem enxuta) vs **Yocto Project** (poderoso, usado na indústria): visão geral
- [ ] **Boot no PC**: firmware (BIOS/UEFI) → GRUB → kernel → initramfs → systemd
- [ ] **Boot embarcado**: ROM do SoC → SPL → **U-Boot** → kernel + DTB → rootfs → init
- [ ] **initramfs**: o "mini sistema" que monta o disco de verdade; `update-initramfs`
- [ ] `systemd-analyze` e `systemd-analyze blame` (o que deixa o boot lento)

### 📚 Tópicos — performance e depuração
- [ ] Carga e memória: `uptime` (*load average*), `free -h`, `vmstat 1`, `htop`
- [ ] Disco: `iostat -xz 1` (pacote `sysstat`), `iotop`
- [ ] Rastreamento: `strace` (syscalls), `lsof` (arquivos abertos), `perf` e `ltrace` (visão geral)

### ⌨️ Kernel, /proc e /sys
```bash
uname -r                               # versão do kernel
lsmod | head                           # módulos carregados
modinfo usbserial | head               # informações de um módulo
sudo modprobe ftdi_sio                 # carrega o driver de adaptador USB-serial FTDI (geralmente automático)
cat /proc/cpuinfo | grep "model name" | head -1
cat /proc/meminfo | head -5
cat /proc/$$/status | head             # $$ = PID do seu próprio shell
cat /proc/cmdline                      # parâmetros que o bootloader passou ao kernel
cat /sys/class/thermal/thermal_zone0/temp     # temperatura em milésimos de °C (ex.: 48000 = 48 °C)
ls /sys/class/net/                            # interfaces de rede
cat /sys/class/net/*/address                  # endereços MAC
dmesg -w                    # deixe rodando e espete um pendrive ou adaptador USB-serial: veja o kernel reagir
udevadm monitor             # o mesmo, do ponto de vista do udev
lsusb && lsblk
```

> ⚠️ **`dd`, `mkfs`, `fdisk` e `parted` destroem dados** se você errar o dispositivo. `/dev/sda` pode ser o seu
> disco do sistema. Sempre confira com `lsblk` **antes e depois** de espetar o cartão/pendrive e confirme o tamanho.
> Para gravar imagem em cartão SD, prefira ferramentas com interface (Raspberry Pi Imager, balenaEtcher). Se for
> usar `dd`:
> ```bash
> lsblk                                         # identifique o dispositivo CERTO (ex.: /dev/sdX — é exemplo!)
> sudo dd if=imagem.img of=/dev/sdX bs=4M status=progress conv=fsync
> ```

### ⌨️ GPIO com libgpiod
```bash
sudo apt install gpiod
gpiodetect                     # lista os controladores (gpiochip0, gpiochip1...)
gpioinfo                       # lista as linhas (pinos) e quem está usando
# A sintaxe mudou entre as versões! Veja a sua com: gpioset --version
# libgpiod 1.x:
gpioset gpiochip0 17=1         # coloca a linha 17 em nível alto (acende um LED, por exemplo)
gpioget gpiochip0 27           # lê a linha 27
# libgpiod 2.x:
gpioset -c gpiochip0 17=1      # na v2 o gpioset fica segurando a linha até você apertar Ctrl+C
gpioget -c gpiochip0 27
```
> 🔧 Para quem vem da bancada: GPIO de Raspberry/Orange Pi trabalha em **3,3 V e não tolera 5 V**. Use resistor
> limitador no LED (ex.: 330 Ω) e transistor/relé com driver para cargas maiores. O número da "linha" do gpiochip
> nem sempre é o número do pino físico; confira o pinout da sua placa. No Raspberry Pi 5 o chip do header pode
> aparecer com outro número dependendo do kernel: use `gpiodetect` e `gpioinfo`.

### ⌨️ Serial (UART)
```bash
sudo usermod -aG dialout $USER    # permissão para usar portas seriais (saia e entre de novo na sessão)
dmesg | grep tty                   # descobre o nome: ttyUSB0 (FTDI/CH340/CP210x) ou ttyACM0
screen /dev/ttyUSB0 115200         # sair: Ctrl+A e depois K (confirme com y)
minicom -D /dev/ttyUSB0 -b 115200  # sair: Ctrl+A e depois X
picocom -b 115200 /dev/ttyUSB0     # sair: Ctrl+A e depois Ctrl+X
```
> 🔧 Ligação: **TX do adaptador → RX da placa**, **RX → TX**, **GND comum**, e **não ligue o VCC** se a placa já
> tem fonte. Confira se o adaptador está em 3,3 V. Com um console serial você vê o **boot inteiro** (U-Boot e
> kernel) e consegue recuperar placas "mortas" que não dão vídeo nem rede. É a ferramenta número 1 de quem faz
> reparo e desenvolvimento embarcado.

### ⌨️ Device tree
```bash
sudo apt install device-tree-compiler
ls /proc/device-tree/                                     # existe em placas ARM (não em PC x86 comum)
dtc -I fs -O dts /sys/firmware/devicetree/base 2>/dev/null | less   # "descompila" a árvore em uso
dtc -I dtb -O dts minha-placa.dtb -o minha-placa.dts      # .dtb -> .dts legível
dtc -I dts -O dtb minha-placa.dts -o minha-placa.dtb      # .dts -> .dtb
# No Raspberry Pi, overlays são ativados em config.txt (ex.: dtoverlay=..., dtparam=i2c_arm=on)
```

### ⌨️ Compilação cruzada (compilar no PC, rodar na placa ARM)
```bash
sudo apt install gcc-aarch64-linux-gnu qemu-user
cat > ola.c <<'EOF'
#include <stdio.h>
int main(void) { printf("Ola da placa ARM!\n"); return 0; }
EOF
gcc ola.c -o ola-x86                         # para o seu PC
aarch64-linux-gnu-gcc ola.c -o ola-arm64     # para placa ARM 64 bits (Pi 3/4/5, Orange Pi, Oracle Ampere)
file ola-x86 ola-arm64                       # compare a arquitetura
qemu-aarch64 -L /usr/aarch64-linux-gnu ./ola-arm64   # roda o binário ARM no PC, emulado
scp ola-arm64 tecnico@placa:/tmp/            # ou copie para a placa real
```

### ⌨️ Buildroot (visão geral prática)
```bash
# Requer espaço (10 GB ou mais) e paciência: a primeira compilação pode levar mais de uma hora.
sudo apt install build-essential git rsync bc cpio unzip file wget libncurses-dev
git clone https://gitlab.com/buildroot.org/buildroot.git
cd buildroot
make list-defconfigs | grep qemu      # placas emuladas disponíveis
make qemu_x86_64_defconfig            # ou raspberrypi4_64_defconfig para um Pi 4 real
make menuconfig                       # escolha pacotes (BusyBox, dropbear para SSH, python3...)
make                                  # gera bootloader, kernel e rootfs em output/images/
# Como rodar no QEMU: veja board/qemu/x86_64/readme.txt
```
**Buildroot ou Yocto?** Buildroot é ótimo para aprender e para produtos simples: um `make` gera a imagem inteira.
O Yocto Project (com *layers*, *recipes* e o BitBake) é mais complexo, mas é o padrão de muitas empresas e
fabricantes de SoC. Aprenda o conceito com Buildroot e conheça o Yocto quando for para a indústria.

### ⌨️ Boot e U-Boot
```bash
systemd-analyze                 # quanto tempo o boot levou
systemd-analyze blame | head    # quem mais atrasou
ls /boot                        # kernel (vmlinuz), initramfs (initrd.img), configs
sudo update-initramfs -u        # regenera o initramfs (Debian/Ubuntu)
```
No console serial de uma placa com U-Boot, aperte uma tecla durante a contagem regressiva para cair no prompt:
```
=> printenv                     # variáveis de ambiente do bootloader
=> printenv bootargs            # parâmetros que vão para o kernel
=> help                         # comandos disponíveis
=> boot                         # segue o boot normal
```
> ⚠️ Evite `saveenv` e comandos de escrita em flash (`mmc write`, `sf erase`) sem saber exatamente o que fazem:
> dá para deixar a placa sem boot.

### ⌨️ Performance e depuração
```bash
uptime                          # load average: compare com o número de núcleos (nproc)
free -h                         # "available" é o que importa, não "free"
vmstat 1 5                      # CPU, memória, swap e I/O a cada segundo
sudo apt install sysstat htop strace lsof
iostat -xz 1                    # %util perto de 100% = disco gargalo (comum em HD velho e cartão SD barato)
htop                            # F5 = árvore, F6 = ordenar, F9 = enviar sinal
strace -c ls > /dev/null        # resumo das syscalls que o ls faz
sudo strace -p 1234 -f          # espiona um processo em execução
sudo lsof -i :22                # quem está usando a porta 22
```

### 🕹️ Missão — "Pisca-LED pelo terminal" (ou versão sem placa)
**Com placa:** ligue um LED com resistor em uma GPIO, faça-o piscar com um script Bash usando `gpioset`, e
acompanhe o boot da placa por um adaptador USB-serial com `screen`. Registre a saída do U-Boot.
**Sem placa:** compile um programa C para ARM64, rode-o com `qemu-aarch64`, gere uma imagem Buildroot para QEMU e
dê boot nela. Depois use `strace` para contar as syscalls do seu programa.

### 🔌 Conexão com embarcados
Este nível **é** o Linux embarcado. Drivers expostos em `/dev` e `/sys`, pinos controlados via libgpiod, console
serial para depurar boot, device tree descrevendo o hardware, toolchain cruzado para gerar binários ARM e
Buildroot/Yocto para montar o sistema inteiro: é exatamente o fluxo de trabalho de quem desenvolve para
roteadores, gateways IoT, automação industrial, multimídia automotiva e equipamentos médicos. Continue em
[04-embarcados.md](04-embarcados.md).

### ✅ Checkpoint
- Explico o caminho do boot de um PC e de uma placa ARM, etapa por etapa.
- Leio um trecho de device tree e reconheço um nó de I2C ou GPIO.
- Compilo para ARM no meu PC e provo com `file` que o binário é ARM.
- Uso console serial para ver o boot de uma placa (ou explico como faria).
- Uso `htop`, `iostat` e `strace` para achar o gargalo de um sistema lento.

## 🏆 Projeto final — "Ressurreição": PC velho vira servidor Linux

**Insígnia final: 🏅 Necromante de Hardware**

Pegue uma placa-mãe/PC parado na oficina (ou uma VM Always Free da Oracle Cloud) e transforme num servidor Linux
acessível de qualquer lugar, com SSH seguro. No fim, documente tudo num repositório do GitHub: isso vira
**portfólio** para vagas de suporte, infraestrutura, DevOps e embarcados.

### Etapa 1 — Hardware (sua especialidade)
- [ ] Limpeza, troca de pasta térmica, inspeção de capacitores estufados
- [ ] Teste de memória com **MemTest86+** (pendrive bootável)
- [ ] Saúde do disco: depois de instalar, `sudo smartctl -a /dev/sda` (pacote `smartmontools`); prefira SSD, mesmo pequeno
- [ ] BIOS/UEFI: ativar **"Restore on AC Power Loss"** (liga sozinho após queda de energia), desativar boot por dispositivos desnecessários, ativar **Wake-on-LAN** se quiser
- [ ] Conectar por **cabo de rede** (mais estável que Wi-Fi para servidor)

### Etapa 2 — Instalação
- [ ] Gravar **Ubuntu Server LTS** ou **Debian** num pendrive (Ventoy ou similar)
- [ ] Instalar com **OpenSSH server** marcado, usuário não-root
- [ ] Primeira coisa após o boot: `sudo apt update && sudo apt full-upgrade`

### Etapa 3 — Rede com IP fixo
Melhor opção: **reserva de DHCP** no roteador (amarra o MAC do servidor a um IP). Alternativa, no Ubuntu Server
com netplan (o nome da interface, ex. `enp3s0`, vem de `ip -br a`):
```yaml
# /etc/netplan/01-servidor.yaml   (proteja com: sudo chmod 600 /etc/netplan/01-servidor.yaml)
network:
  version: 2
  ethernets:
    enp3s0:
      dhcp4: false
      addresses: [192.168.0.50/24]
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```
```bash
sudo netplan try      # aplica e DESFAZ sozinho em 120 s se você não confirmar: protege contra perder o acesso
```

### Etapa 4 — Segurança (checklist do Nível 5)
- [ ] Login SSH só por chave, `PermitRootLogin no`
- [ ] `ufw` com `deny incoming` e só SSH liberado
- [ ] `fail2ban` ativo para `sshd`
- [ ] `unattended-upgrades` configurado
- [ ] Nenhuma porta aberta no roteador; acesso externo via **Tailscale**, **WireGuard** ou **Cloudflare Tunnel**

### Etapa 5 — Serviços e automação
- [ ] Um serviço útil: página web (nginx em Docker), compartilhamento de arquivos, ou o `site.service` do Nível 5
- [ ] Script de **relatório diário** (do Nível 4) agendado no cron
- [ ] **Backup** automático com rotação para um segundo disco ou outra máquina (`rsync` via SSH)
- [ ] Monitoramento básico: `htop`, `journalctl -p err -b`, temperatura e SMART

### Etapa 6 — Prova e documentação
- [ ] Do celular (fora do Wi-Fi de casa, usando o túnel/VPN), conecte por SSH e rode `uptime`
- [ ] Desligue a energia da tomada e ligue de novo: o servidor volta sozinho e os serviços sobem?
- [ ] Crie o repositório `servidor-caseiro` no GitHub com: README (fotos do hardware, especificações, diagrama de
      rede), seus scripts, arquivos de configuração **sem segredos** (nunca suba chaves privadas, senhas ou tokens)
      e uma seção "o que aprendi"

> ☁️ **Variante Oracle Cloud:** pule as etapas 1 e 3, crie uma instância Always Free (Ubuntu), libere portas na
> *Security List* e siga das etapas 4 a 6. Bônus: faça o servidor de casa e o da nuvem se enxergarem por WireGuard
> ou Tailscale.

## 📚 Recursos gratuitos

**Para começar (iniciante)**
- [Linux Journey](https://linuxjourney.com/) — trilha didática e interativa, do básico a redes e kernel
- [Ubuntu: The Linux command line for beginners](https://ubuntu.com/tutorials/command-line-for-beginners) — tutorial oficial
- [Guia Foca GNU/Linux](https://www.guiafoca.org/) — clássico brasileiro, em português, do iniciante ao avançado
- [The Linux Command Line (William Shotts)](https://linuxcommand.org/tlcl.php) — livro completo, PDF gratuito
- [explainshell](https://explainshell.com/) — cole um comando e veja cada parte explicada
- [tldr pages](https://tldr.sh/) — exemplos práticos e curtos de cada comando

**Para praticar (gamificado)**
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) — jogo de SSH, permissões, pipes e redes, fase a fase
- [Learn Git Branching](https://learngitbranching.js.org/?locale=pt_BR) — git visual e interativo, em português
- `vimtutor` — já vem instalado junto com o vim

**Referência**
- [Páginas de manual (man7.org)](https://man7.org/linux/man-pages/) — as man pages online
- [Documentação do Ubuntu Server](https://ubuntu.com/server/docs) e [Ubuntu Help](https://help.ubuntu.com/)
- [Arch Wiki](https://wiki.archlinux.org/) — referência técnica excelente, mesmo para quem usa outra distro
- [ShellCheck](https://www.shellcheck.net/) — analisador de scripts de shell
- [The Art of Command Line](https://github.com/jlevy/the-art-of-command-line) — dicas condensadas (tem tradução para português)
- [crontab.guru](https://crontab.guru/) — monta e explica expressões do cron
- [Pro Git em português](https://git-scm.com/book/pt-br/v2) — livro oficial do git

**Ambientes e ferramentas**
- [Instalar o WSL (Microsoft Learn)](https://learn.microsoft.com/pt-br/windows/wsl/install) · [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/)
- [VirtualBox](https://www.virtualbox.org/) · [Ventoy](https://www.ventoy.net/) · [MemTest86+](https://www.memtest.org/)
- [Docker — Get started](https://docs.docker.com/get-started/)
- [WireGuard Quick Start](https://www.wireguard.com/quickstart/) · [Tailscale](https://tailscale.com/) · [Cloudflare Zero Trust / Tunnel (docs)](https://developers.cloudflare.com/cloudflare-one/)

**Avançado e embarcados**
- [Documentação do kernel Linux](https://docs.kernel.org/)
- [Bootlin: materiais de treinamento](https://bootlin.com/docs/) — slides e laboratórios gratuitos de Linux embarcado, kernel, Buildroot e Yocto (referência mundial)
- [Manual do Buildroot](https://buildroot.org/downloads/manual/manual.html)
- [Documentação do Yocto Project](https://docs.yoctoproject.org/)
- [libgpiod (repositório no kernel.org)](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)
- [Documentação do Raspberry Pi](https://www.raspberrypi.com/documentation/)

---

> 💼 Dica de carreira: cada missão concluída pode virar um repositório ou um post curto no LinkedIn. Recrutador de
> vaga remota adora ver **prova de trabalho**, não só certificado.

## ➡️ Próximo passo

Com o terminal dominado, você tem o ambiente perfeito para programar. A próxima trilha é
**[🐍 02 — Python](02-python.md)**: automatizar o servidor que você montou, ler sensores pela GPIO, falar com a
porta serial e criar APIs. Tudo o que você aprendeu aqui (pipes, permissões, systemd, SSH) continua sendo usado lá.

Voltar para a [visão geral do roteiro](README.md).
