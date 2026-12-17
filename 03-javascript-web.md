# 🌐 Trilha 03 — JavaScript para Web: da Bancada ao Navegador

> *"Você já sabe achar um capacitor estufado numa placa. Agora vai aprender a achar um `undefined` estufado no código."*

Esta é a terceira trilha do **roteiro-de-estudos-dev**. A ideia é simples: pegar quem vive de assistência técnica (multímetro, ferro de solda, ordens de serviço) e levar até o nível de construir, publicar e manter aplicações web completas, **usando só recursos gratuitos**. Tudo é pensado para quem quer trabalho remoto e quer entender como a web conversa com hardware de verdade (ESP32, Raspberry Pi, sensores, sistemas embarcados).

📍 **Trilhas do roteiro:** [README](README.md) · [01 Linux/Terminal](01-linux-terminal.md) · [02 Python](02-python.md) · **03 JavaScript Web** · [04 Embarcados](04-embarcados.md)

---

## 🗺️ Mapa da trilha

```mermaid
flowchart TD
    A["🧭 Nível 0<br/>Como a web funciona"] --> B["🧱 Nível 1<br/>HTML + CSS + Acessibilidade"]
    B --> C["⚙️ Nível 2<br/>JS Fundamentos"]
    C --> D["🖱️ Nível 3<br/>DOM e Eventos"]
    D --> E["⏳ Nível 4<br/>Assíncrono, APIs e Módulos"]
    E --> F["🧰 Nível 5<br/>Ferramentas, TypeScript e React"]
    F --> G["🗄️ Nível 6<br/>Back-end, Banco, Segurança, Testes e Deploy"]
    G --> H["🚀 Nível 7<br/>Avançadíssimo + Web e Hardware"]
    H --> I["🔌 Trilha 04<br/>Sistemas Embarcados"]

    P1["📄 Site da assistência"] -.-> B
    P2["📋 Formulário de orçamento"] -.-> D
    P3["🛠️ Painel de OS"] -.-> F
    P4["🖥️ Status do servidor caseiro"] -.-> G
    P5["📡 Dashboard IoT"] -.-> H
```

---

## 🎮 Regras do jogo

| Regra | Como funciona |
|---|---|
| 🧪 **XP** | Cada nível vale XP. Você só "sobe de nível" quando passa no ✅ Checkpoint. |
| 🕹️ **Missões** | Desafios práticos. Faça **sem copiar** a solução; consulte a documentação. |
| 🏅 **Conquistas** | Cada nível desbloqueia uma conquista. Coloque no seu README do GitHub. |
| 📦 **Portfólio** | Todo projeto vai para um repositório público, com README e print. |
| 🔁 **Commit diário** | Nem que seja 1 linha. Constância vence intensidade. |
| 💸 **Custo zero** | Tudo aqui usa ferramentas e hospedagens gratuitas. |

**Pré-requisitos:** ter passado pela [Trilha 01 (Linux/Terminal)](01-linux-terminal.md) ajuda muito; ter visto o básico de Python na [Trilha 02](02-python.md) faz a lógica de programação ficar familiar. Se você já sabe `if`, `for` e funções em Python, vai voar no Nível 2.

**Equipamento mínimo:** qualquer PC (até aquele velho que ia virar sucata), navegador Chrome/Edge ou Firefox, [VS Code](https://code.visualstudio.com/) e [Node.js LTS](https://nodejs.org/).

**Tempo estimado:** 8 a 12 meses estudando de 1h30 a 2h por dia. Não é corrida.

---

## 🧭 Nível 0 — Como a web funciona  `+100 XP`

🎯 **Objetivo:** entender o caminho completo entre digitar um endereço e ver a página. É o "diagrama em blocos" da web: sem ele, você conserta no chute.

📚 **Tópicos**
- [ ] Cliente e servidor: quem pede e quem responde
- [ ] URL por partes: protocolo, domínio, porta, caminho, query string (`?os=123`), fragmento (`#topo`)
- [ ] DNS: como `meusite.com` vira um IP (registros A, AAAA, CNAME); TCP/IP e portas (80 HTTP, 443 HTTPS, 22 SSH)
- [ ] HTTP: métodos (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), cabeçalhos, corpo
- [ ] Códigos de status: 2xx sucesso, 3xx redirecionamento, 4xx erro do cliente, 5xx erro do servidor
- [ ] HTTPS e TLS: certificado, cadeado, por que senha em HTTP puro é exposição total
- [ ] O que o navegador faz: baixa HTML → monta o DOM → baixa CSS e JS → renderiza → executa scripts
- [ ] Front-end vs back-end vs banco de dados
- [ ] IP local (`192.168.x.x`) vs IP público; o que é NAT e por que seu servidor caseiro não aparece na internet "sozinho"

💻 **Exemplo: olhando o HTTP "no osciloscópio"**
```bash
# Ver só os cabeçalhos da resposta
curl -I https://developer.mozilla.org

# Ver a conversa inteira (requisição > e resposta <)
curl -v https://example.com -o /dev/null

# Descobrir o IP de um domínio
nslookup example.com
```

Uma requisição HTTP (e a resposta) é só texto:

```http
GET /api/ordens?status=aberta HTTP/1.1
Host: oficina.exemplo.com
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json

[{"id": 42, "aparelho": "Notebook", "status": "aberta"}]
```

🕹️ **Missão "Raio-X do site":** abra o DevTools (`F12`) → aba **Network** → recarregue o site de uma loja de peças. Anote: quantas requisições, qual o maior arquivo, quais códigos de status apareceram e quanto tempo levou o carregamento total. Faça um `curl -I` no mesmo site e compare os cabeçalhos.

🔌 **Conexão com embarcados:** um ESP32 com Wi-Fi pode ser **servidor HTTP**. Quando você digita `http://192.168.0.50` e aparece a página de configuração de um roteador, câmera IP ou impressora, é um sistema embarcado servindo HTML. Tudo que você aprende aqui vale para esses aparelhos.

✅ **Checkpoint:** explique em voz alta (ou num post) o que acontece entre apertar Enter em `https://google.com` e a página aparecer, citando DNS, TCP, TLS, HTTP e renderização.

🏅 **Conquista:** *Leitor de Protocolos*

---

## 🧱 Nível 1 — HTML semântico, CSS e Acessibilidade  `+300 XP`

🎯 **Objetivo:** construir páginas bem estruturadas, bonitas e responsivas, que funcionem no celular e para qualquer pessoa, inclusive quem usa leitor de tela.

📚 **Tópicos — HTML**
- [ ] Estrutura: `<!DOCTYPE html>`, `<html lang="pt-BR">`, `<head>`, `<meta charset>`, `<meta name="viewport">`
- [ ] Tags semânticas: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- [ ] Títulos em hierarquia (`h1` → `h6`), listas, links, imagens com `alt`, tabelas só para dados (não para layout!)
- [ ] Formulários: `form`, `label`, `input` (`type="email"`, `tel`, `number`, `date`), `select`, `textarea`, validação nativa (`required`, `pattern`, `min`)
- [ ] Meta tags de SEO e Open Graph (preview bonito no WhatsApp)

📚 **Tópicos — CSS**
- [ ] Seletores, especificidade e cascata; unidades `px`, `rem`, `%`, `vw/vh`, `fr`
- [ ] Box model: `content`, `padding`, `border`, `margin` e `box-sizing: border-box`
- [ ] Flexbox (uma dimensão) e Grid (duas dimensões)
- [ ] Responsividade: mobile first, `@media`, `clamp()`
- [ ] Variáveis CSS (`--cor-primaria`), modo escuro com `prefers-color-scheme`, transições e animações simples

📚 **Tópicos — Acessibilidade (a11y)**
- [ ] Contraste de cores adequado
- [ ] Navegação só pelo teclado (`Tab`, `Enter`, `Esc`) e foco visível
- [ ] `label` ligado ao `input` via `for`/`id`
- [ ] ARIA só quando o HTML nativo não resolve (`aria-live`, `aria-expanded`)
- [ ] Testar com Lighthouse (DevTools) e com leitor de tela (NVDA no Windows, Orca no Linux)

💻 **Exemplo: esqueleto semântico do site da assistência**
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Bancada Digital — Assistência Técnica</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Bancada Digital</h1>
    <nav aria-label="Principal"><a href="#servicos">Serviços</a> <a href="#orcamento">Orçamento</a></nav>
  </header>
  <main>
    <section id="servicos">
      <h2>Serviços</h2>
      <ul class="cards">
        <li class="card">Reparo de placa-mãe</li>
        <li class="card">Troca de tela</li>
        <li class="card">Microssoldagem BGA</li>
      </ul>
    </section>
    <section id="orcamento">
      <h2>Peça um orçamento</h2>
      <form>
        <label for="aparelho">Aparelho</label>
        <input id="aparelho" name="aparelho" required>
        <label for="defeito">Defeito</label>
        <textarea id="defeito" name="defeito" rows="4" required></textarea>
        <button type="submit">Enviar</button>
      </form>
    </section>
  </main>
  <footer><p>&copy; 2026 Bancada Digital</p></footer>
</body>
</html>
```

💻 **Exemplo: CSS moderno, responsivo e com modo escuro**
```css
*, *::before, *::after { box-sizing: border-box; }

:root {
  --cor-fundo: #f7f7f8;
  --cor-texto: #1d1d1f;
  --cor-destaque: #0a7d4f;
}

@media (prefers-color-scheme: dark) {
  :root { --cor-fundo: #121214; --cor-texto: #ececec; }
}

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  background: var(--cor-fundo);
  color: var(--cor-texto);
  font-size: clamp(1rem, 0.9rem + 0.5vw, 1.125rem);
}

/* Flexbox: uma dimensão */
header { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; padding: 1rem; }

/* Grid: cards que se reorganizam sozinhos, sem media query */
.cards {
  list-style: none;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}

.card { padding: 1.5rem; border-radius: 12px; border-left: 4px solid var(--cor-destaque); }

a:focus-visible, button:focus-visible { outline: 3px solid var(--cor-destaque); outline-offset: 2px; }
```

🕹️ **Missão "Vitrine da Bancada":** crie o site institucional de uma assistência técnica (pode ser fictícia ou a sua): página inicial, lista de serviços em grid, seção "Como funciona" (recebimento → diagnóstico → orçamento → reparo → entrega), mapa/contato e formulário de orçamento. Precisa funcionar bem em 360px de largura e tirar **90+ em Acessibilidade** no Lighthouse. Publique no **GitHub Pages**.

🔌 **Conexão com embarcados:** painéis web de equipamentos embarcados (roteadores, inversores solares, CLPs com interface web) rodam em memória mínima. HTML semântico e CSS enxuto, sem frameworks pesados, é exatamente o que cabe na flash de um ESP32 (alguns MB). Aprender a fazer bonito com pouco código é uma habilidade de ouro.

✅ **Checkpoint:** sem consultar, monte um layout com cabeçalho, barra lateral e conteúdo usando Grid, que vire uma coluna só abaixo de 768px.

🏅 **Conquista:** *Arquiteto de Caixinhas*

---

## ⚙️ Nível 2 — Fundamentos de JavaScript  `+400 XP`

🎯 **Objetivo:** dominar a linguagem em si: tipos, controle de fluxo, funções, arrays e objetos. Aqui você roda JS no console do navegador e no Node.js.

📚 **Tópicos**
- [ ] Onde o JS roda: navegador (console do DevTools) e Node.js (`node arquivo.js`)
- [ ] `let` e `const` (esqueça `var`); escopo de bloco
- [ ] Tipos primitivos (`string`, `number`, `boolean`, `null`, `undefined`, `bigint`, `symbol`), `typeof`, `===` vs `==` (use sempre `===`)
- [ ] Truthy e falsy; `??` (nullish) vs `||`; encadeamento opcional `?.`; template strings `` `OS nº ${id}` ``
- [ ] `if/else`, `switch`, operador ternário, `for`, `for...of`, `while`
- [ ] Funções: declaração, expressão, arrow function, parâmetros padrão, rest (`...args`); escopo, closures e o famoso `this`
- [ ] Arrays: `push`, `pop`, `slice`, `splice`, `includes` e os métodos `map`, `filter`, `reduce`, `find`, `some`, `every`, `toSorted`
- [ ] Objetos, `Object.keys/values/entries`, desestruturação e spread (`...`)
- [ ] Classes (`class`, `constructor`, `extends`) e noção de protótipo
- [ ] Erros: `try/catch/finally`, `throw new Error()`
- [ ] Datas com `Date` e formatação com `Intl` (`Intl.NumberFormat` para R$)

💻 **Exemplo: ordens de serviço com métodos de array**
```js
const ordens = [
  { id: 1, cliente: "Ana", aparelho: "iPhone 11", valor: 350, status: "aberta" },
  { id: 2, cliente: "Bruno", aparelho: "Notebook Dell", valor: 480, status: "pronta" },
  { id: 3, cliente: "Carla", aparelho: "PS4", valor: 220, status: "aberta" },
  { id: 4, cliente: "Diego", aparelho: "Placa ATX", valor: 600, status: "entregue" },
];

const abertas = ordens.filter((os) => os.status === "aberta");
const resumo = ordens.map(({ id, aparelho }) => `#${id} - ${aparelho}`);
const faturamento = ordens
  .filter((os) => os.status === "entregue")
  .reduce((total, os) => total + os.valor, 0);
const maisCaras = ordens.toSorted((a, b) => b.valor - a.valor);
const daCarla = ordens.find((os) => os.cliente === "Carla");

const brl = new Intl.NumberFormat("pt-BR", { style: "currency", currency: "BRL" });

console.log(abertas.length);          // 2
console.log(resumo);                  // ["#1 - iPhone 11", ...]
console.log(brl.format(faturamento)); // "R$ 600,00"
console.log(maisCaras[0].aparelho);   // "Placa ATX"
console.log(daCarla?.telefone ?? "sem telefone"); // "sem telefone"
```

💻 **Exemplo: funções de bancada (Lei de Ohm e closures)**
```js
// Lei de Ohm: V = R × I
const corrente = (tensao, resistencia) => {
  if (resistencia <= 0) throw new Error("Resistência deve ser maior que zero");
  return tensao / resistencia;
};

// Resistores em paralelo: 1/Req = 1/R1 + 1/R2 + ...
const paralelo = (...resistores) =>
  1 / resistores.reduce((soma, r) => soma + 1 / r, 0);

// Closure: um contador de OS que "lembra" o último número
function criarGeradorDeOS(inicio = 1000) {
  let atual = inicio;
  return () => ++atual;
}

const proximaOS = criarGeradorDeOS();
console.log(corrente(5, 220).toFixed(4)); // "0.0227" (A)
console.log(paralelo(100, 100));          // 50
console.log(proximaOS(), proximaOS());    // 1001 1002
```

🕹️ **Missão "Decodificador de Resistores":** escreva uma função `decodificarResistor(["marrom", "preto", "vermelho", "dourado"])` que retorne `{ ohms: 1000, texto: "1 kΩ", tolerancia: "±5%" }`. Suporte 4 e 5 faixas, lance erro para cor inválida e escreva pelo menos 8 casos de teste com `console.assert`. Bônus: uma função que faz o caminho inverso (valor → cores).

🔌 **Conexão com embarcados:** operadores bit a bit (`&`, `|`, `^`, `<<`, `>>`) são o pão de cada dia em firmware. Em JS eles também existem e você vai usá-los para ler bytes vindos de sensores (ex.: juntar dois bytes de um ADC de 12 bits: `(alto << 8) | baixo`). Estude também `Uint8Array` e `DataView`: são a ponte entre JS e dados binários de hardware.

✅ **Checkpoint:** resolva 15 exercícios de lógica (no [freeCodeCamp](https://www.freecodecamp.org/) ou no [javascript.info](https://pt.javascript.info/)) usando `map`, `filter` e `reduce` sem `for` tradicional.

🏅 **Conquista:** *Mestre dos Arrays*

---

## 🖱️ Nível 3 — DOM e Eventos  `+400 XP`

🎯 **Objetivo:** fazer a página reagir ao usuário: ler formulários, criar elementos, responder a cliques e salvar dados no navegador.

📚 **Tópicos**
- [ ] O que é o DOM (a árvore de objetos que representa o HTML)
- [ ] Selecionar (`querySelector`, `querySelectorAll`) e alterar (`textContent`, `classList`, `dataset`, atributos)
- [ ] Criar e remover: `createElement`, `append`, `remove`, `<template>`
- [ ] Eventos: `addEventListener`, objeto `event`, `preventDefault`, `stopPropagation`
- [ ] Bubbling e **delegação de eventos** (um listener para vários itens)
- [ ] Formulários: evento `submit`, `FormData`, validação com `checkValidity()`
- [ ] `localStorage` e `sessionStorage` com `JSON.stringify` / `JSON.parse`
- [ ] Atributo `defer` no `<script>` e `type="module"`
- [ ] ⚠️ Segurança desde já: prefira `textContent` a `innerHTML` com dados do usuário (evita XSS)

💻 **Exemplo: formulário de orçamento que gera uma lista** (use o HTML do Nível 1 com `id="form-orcamento"` no `<form>`, um `<ul id="lista">` e `<script type="module" src="app.js">`)
```js
// app.js
const form = document.querySelector("#form-orcamento");
const lista = document.querySelector("#lista");
const CHAVE = "orcamentos";

let orcamentos = JSON.parse(localStorage.getItem(CHAVE) ?? "[]");

function atualizar() {
  localStorage.setItem(CHAVE, JSON.stringify(orcamentos)); // persiste
  lista.replaceChildren(                                    // e redesenha
    ...orcamentos.map((o) => {
      const li = document.createElement("li");
      li.textContent = `${o.aparelho}: ${o.defeito} `; // textContent = seguro contra XSS
      const btn = document.createElement("button");
      btn.textContent = "Remover";
      btn.dataset.id = o.id;
      li.append(btn);
      return li;
    })
  );
}

form.addEventListener("submit", (evento) => {
  evento.preventDefault();
  const dados = Object.fromEntries(new FormData(form));
  orcamentos.push({ id: crypto.randomUUID(), ...dados });
  atualizar();
  form.reset();
});

// Delegação: um único listener para todos os botões "Remover"
lista.addEventListener("click", (evento) => {
  const id = evento.target.closest("button")?.dataset.id;
  if (!id) return;
  orcamentos = orcamentos.filter((o) => o.id !== id);
  atualizar();
});

atualizar();
```

🕹️ **Missão "Balcão Digital":** transforme o formulário de orçamento do Nível 1 num app funcional: cliente, telefone, aparelho, defeito relatado e prioridade. Os orçamentos aparecem em cards, podem ser filtrados por prioridade, editados e marcados como "aprovado". Tudo persiste no `localStorage`. Bônus: botão que gera uma mensagem pronta para colar no WhatsApp com `navigator.clipboard.writeText()`.

🔌 **Conexão com embarcados:** a lógica "evento → ação" é idêntica à de uma interrupção num microcontrolador (botão pressionado → ISR executa). No navegador, o *event loop* chama seu *handler*; no firmware, o hardware chama a rotina de interrupção. Entender um ajuda a entender o outro.

✅ **Checkpoint:** construa do zero, sem tutorial, uma lista de tarefas com adicionar, concluir, excluir, filtrar e persistência.

🏅 **Conquista:** *Domador do DOM*

---

## ⏳ Nível 4 — Assíncrono, APIs REST, JSON e Módulos  `+500 XP`

🎯 **Objetivo:** buscar e enviar dados pela rede sem travar a página, entender Promises de verdade e organizar código em módulos.

📚 **Tópicos**
- [ ] Síncrono vs assíncrono; callbacks e o "callback hell"
- [ ] Promises: `then`, `catch`, `finally`, estados (pending, fulfilled, rejected); `async/await` com `try/catch`
- [ ] `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`
- [ ] `fetch`: GET, POST com JSON, cabeçalhos, checar `response.ok`; timeout com `AbortController` e `AbortSignal.timeout()`
- [ ] REST: recursos, verbos, códigos de status, paginação
- [ ] JSON: formato, `JSON.parse`, `JSON.stringify`, armadilhas (datas viram string)
- [ ] CORS: por que o navegador bloqueia certas requisições (o servidor é que libera)
- [ ] Módulos ES: `export`, `export default`, `import`, import dinâmico `import()`
- [ ] Event loop do navegador: pilha de chamadas, microtarefas (Promises) e tarefas (timers)

💻 **Exemplo: callback → Promise → async/await**
```js
setTimeout(() => console.log("solda esfriou"), 1000);                     // 1) callback
const esperar = (ms) => new Promise((resolve) => setTimeout(resolve, ms)); // 2) Promise

async function testarPlaca() {                                             // 3) async/await
  console.log("ligando fonte...");
  await esperar(500);
  console.log("medindo tensões...");
  return { v5: 5.02, v12: 11.97 };
}

testarPlaca().then((medidas) => console.log(medidas));
```

💻 **Exemplo: `fetch` robusto com timeout e tratamento de erro**
```js
// api.js
export async function buscarJSON(url, { timeout = 5000, ...opcoes } = {}) {
  const resposta = await fetch(url, {
    ...opcoes,
    signal: AbortSignal.timeout(timeout),
  });
  if (!resposta.ok) {
    throw new Error(`HTTP ${resposta.status} em ${url}`);
  }
  return resposta.json();
}
// POST: buscarJSON(url, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(dados) })
```

```js
// main.js
import { buscarJSON } from "./api.js";

try {
  // Várias requisições em paralelo
  const [usuarios, posts] = await Promise.all([
    buscarJSON("https://jsonplaceholder.typicode.com/users"),
    buscarJSON("https://jsonplaceholder.typicode.com/posts?_limit=5"),
  ]);
  console.log(usuarios.length, posts.length);
} catch (erro) {
  if (erro.name === "TimeoutError") console.error("Servidor demorou demais");
  else console.error("Falhou:", erro.message);
}
```

> 💡 `await` no nível superior (fora de função) só funciona em módulos (`<script type="module">` ou arquivos `.mjs` / `"type": "module"` no Node).

💻 **Exemplo: adivinhe a ordem (event loop)**
```js
console.log("1 - síncrono");
setTimeout(() => console.log("4 - tarefa (timer)"), 0);
Promise.resolve().then(() => console.log("3 - microtarefa (promise)"));
console.log("2 - síncrono");
// Saída: 1, 2, 3, 4 — microtarefas rodam antes do próximo timer
```

🕹️ **Missão "Consulta de CEP e Peças":** faça uma página de cadastro de cliente que preenche o endereço automaticamente a partir do CEP usando a API gratuita do [ViaCEP](https://viacep.com.br/), com indicador de carregamento, mensagem de erro amigável e timeout. Segunda parte: crie um arquivo `pecas.json` (nome, código, estoque, preço) e uma página que busca esse JSON, permite pesquisar com *debounce* e mostra alerta de estoque baixo.

🔌 **Conexão com embarcados:** quase todo dispositivo IoT expõe uma API REST ou envia JSON. O ESP32 responde `{"temp": 27.5}`; sua página faz `fetch` e mostra o valor. E o mundo embarcado é cheio de esperas (sensor demora para converter, rede cai): pensar em timeouts e tratamento de erro desde já é mentalidade de engenheiro.

✅ **Checkpoint:** explique a diferença entre `Promise.all` e `Promise.allSettled` e escreva uma função `comRetentativa(fn, tentativas)` que tenta de novo com espera crescente (*backoff*).

🏅 **Conquista:** *Senhor do Tempo Assíncrono*

---

## 🧰 Nível 5 — Ferramentas Profissionais, TypeScript e React  `+700 XP`

🎯 **Objetivo:** trabalhar como um dev de mercado: projeto com Node/npm, empacotador, linter, formatador, Git, tipagem com TypeScript e interface com componentes em React.

📚 **Tópicos — Ferramentas**
- [ ] Node.js LTS (via `nvm` ou `fnm` no Linux; `fnm` ou instalador oficial no Windows)
- [ ] `npm init`, `package.json`, `dependencies` vs `devDependencies`, `package-lock.json`, scripts (`npm run dev`), `npx`
- [ ] Vite (dev server com recarga instantânea e build otimizado), ESLint (encontra erros) e Prettier (formata)
- [ ] DevTools a fundo: breakpoints, `debugger`, aba Sources, Application (storage), Performance, Lighthouse
- [ ] Git e GitHub: `add`, `commit`, `branch`, `merge`, `pull request`, `.gitignore`, mensagens de commit claras
- [ ] Variáveis de ambiente (`.env`) e por que **nunca** se commita segredo

📚 **Tópicos — TypeScript**
- [ ] Por que tipar: erros pegos antes de rodar, autocompletar, documentação viva
- [ ] Tipos básicos, `type` vs `interface`, uniões (`"aberta" | "pronta"`), opcionais (`?`)
- [ ] Genéricos (`Array<T>`, `Promise<T>`) e narrowing (`typeof`, `in`, uniões discriminadas)
- [ ] `tsconfig.json` com `"strict": true` e tipos utilitários: `Partial`, `Pick`, `Omit`, `Record`

📚 **Tópicos — React**
- [ ] Componentes como funções, JSX, props e composição
- [ ] Estado com `useState`; efeitos com `useEffect` (e quando **não** usar)
- [ ] Listas com `key`, renderização condicional e formulários controlados
- [ ] Levantar estado, `useContext`, `useReducer` e hooks customizados
- [ ] Roteamento (React Router) e busca de dados (TanStack Query, como próximo passo)

> 🧩 **Por que React?** É o mais pedido em vagas, inclusive remotas e internacionais. **Vue** e **Svelte** são alternativas excelentes, com curva de aprendizado mais suave; os conceitos (componentes, estado, reatividade) se transferem. Aprenda um bem, depois os outros ficam fáceis.

💻 **Exemplo: criando o projeto**
```bash
npm create vite@latest painel-os -- --template react-ts
cd painel-os
npm install
npm run dev          # abre em http://localhost:5173
npm run build        # gera a pasta dist/ pronta para publicar
```

💻 **Exemplo: tipos do domínio da assistência**
```ts
// tipos.ts
export type StatusOS = "aberta" | "em_diagnostico" | "aguardando_peca" | "pronta" | "entregue";

export interface OrdemServico {
  id: number;
  cliente: string;
  aparelho: string;
  defeito: string;
  status: StatusOS;
  valor?: number; // opcional até o orçamento sair
}

export function total(ordens: OrdemServico[]): number {
  return ordens.reduce((soma, os) => soma + (os.valor ?? 0), 0);
}
```

💻 **Exemplo: componente React do painel**
```tsx
// PainelOS.tsx
import { useEffect, useState } from "react";
import type { OrdemServico, StatusOS } from "./tipos";

export function PainelOS() {
  const [ordens, setOrdens] = useState<OrdemServico[]>([]);
  const [filtro, setFiltro] = useState<StatusOS | "todas">("todas");
  const [erro, setErro] = useState<string | null>(null);

  useEffect(() => {
    const controle = new AbortController();
    fetch("/api/ordens", { signal: controle.signal })
      .then((r) => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json() as Promise<OrdemServico[]>;
      })
      .then(setOrdens)
      .catch((e) => {
        if (e.name !== "AbortError") setErro(e.message);
      });
    return () => controle.abort(); // limpeza ao desmontar
  }, []);

  const visiveis = filtro === "todas" ? ordens : ordens.filter((os) => os.status === filtro);
  if (erro) return <p role="alert">Erro ao carregar: {erro}</p>;

  return (
    <section>
      <label htmlFor="filtro">Status</label>
      <select id="filtro" value={filtro} onChange={(e) => setFiltro(e.target.value as StatusOS | "todas")}>
        <option value="todas">Todas</option>
        <option value="aberta">Abertas</option>
        <option value="pronta">Prontas</option>
      </select>
      <ul>
        {visiveis.map((os) => (
          <li key={os.id}>#{os.id} — {os.aparelho} ({os.cliente}): <strong>{os.status}</strong></li>
        ))}
      </ul>
    </section>
  );
}
```

🕹️ **Missão "Painel de Ordens de Serviço":** com Vite + React + TypeScript, crie um painel estilo *kanban* com colunas (Aberta → Diagnóstico → Aguardando peça → Pronta → Entregue). Cada OS é um card que muda de coluna com botões (bônus: arrastar e soltar). Filtros por cliente e aparelho, contador por coluna e total em R$. Por enquanto os dados vêm de um JSON local ou do `localStorage`. ESLint e Prettier configurados, repositório com README e GIF de demonstração.

🔌 **Conexão com embarcados:** TypeScript e tipagem forte deixam o JS mais próximo do rigor de C/C++ em firmware: você define a "forma" exata dos dados que o dispositivo envia (`interface Leitura { sensor: string; valor: number; ts: number }`) e o compilador reclama se algo não bate. Muitas IDEs e ferramentas de embarcados modernas (e o próprio VS Code com PlatformIO) são feitas com tecnologias web.

✅ **Checkpoint:** recrie o app do Nível 3 em React + TypeScript com `strict` ligado, zero erros no ESLint e build publicado.

🏅 **Conquista:** *Ferramenteiro Profissional*

---

## 🗄️ Nível 6 — Back-end com Node, Banco de Dados, Segurança, Testes e Deploy  `+1000 XP`

🎯 **Objetivo:** virar *full stack*: criar a API, guardar dados num banco de verdade, proteger contra ataques comuns, testar automaticamente e publicar de graça, inclusive no seu próprio servidor caseiro ou na Oracle Cloud.

📚 **Tópicos — Back-end**
- [ ] Node.js fora do navegador: `node:fs`, `node:path`, `node:os`, `node:http`; `node --watch` e `node --env-file=.env`
- [ ] Express (mais material didático) ou Fastify (mais rápido, validação por schema)
- [ ] Rotas, parâmetros (`/ordens/:id`), query string, corpo JSON, middlewares
- [ ] Validação de entrada (ex.: Zod) — **nunca confie no cliente**
- [ ] Tratamento centralizado de erros, códigos HTTP corretos e logs estruturados

📚 **Tópicos — Banco de dados**
- [ ] SQL essencial: `CREATE TABLE`, `INSERT`, `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, `UPDATE`, `DELETE`
- [ ] Chaves primárias e estrangeiras, índices, transações
- [ ] SQLite (arquivo único, ótimo para começar) e PostgreSQL (o relacional mais usado em produção)
- [ ] **Consultas parametrizadas** (proteção contra SQL injection)
- [ ] Noções de ORM / query builder: Prisma, Drizzle ou Knex; migrações

📚 **Tópicos — Autenticação e segurança (OWASP básico)**
- [ ] Hash de senha com bcrypt ou argon2 (nunca guardar senha em texto puro)
- [ ] Sessão com cookie `HttpOnly`, `Secure`, `SameSite` vs tokens JWT; autorização (o usuário **pode** fazer isso?)
- [ ] **XSS**: escapar saída, `textContent`, Content-Security-Policy
- [ ] **CSRF**: cookies `SameSite`, tokens anti-CSRF em formulários
- [ ] **SQL injection**: sempre parâmetros, nunca concatenar strings
- [ ] **CORS**: liberar só as origens necessárias
- [ ] HTTPS em tudo (Let's Encrypt é gratuito), cabeçalhos de segurança (Helmet), rate limiting no login, segredos fora do código
- [ ] Ler o [OWASP Top 10](https://owasp.org/www-project-top-ten/)

📚 **Tópicos — Testes**
- [ ] Pirâmide de testes: unitários (muitos) → integração → ponta a ponta (poucos)
- [ ] Vitest para unidades e integração; Playwright para ponta a ponta no navegador real

📚 **Tópicos — Deploy gratuito**
- [ ] Front-end estático: GitHub Pages, Vercel ou Netlify (planos gratuitos)
- [ ] Servidor próprio: PC velho com Linux (veja [Trilha 01](01-linux-terminal.md)) ou Oracle Cloud Always Free
- [ ] Nginx como proxy reverso + certificado com Certbot (Let's Encrypt)
- [ ] Manter o Node rodando: PM2 ou systemd, ou containers com Docker; firewall (`ufw`), usuário sem root, SSH com chave
- [ ] Expor servidor caseiro com segurança: Cloudflare Tunnel ou Tailscale (planos gratuitos) em vez de abrir portas no roteador

💻 **Exemplo: API de ordens de serviço com Express + SQLite**
```bash
npm init -y
npm pkg set type=module
npm install express better-sqlite3
```

```js
// server.js
import express from "express";
import Database from "better-sqlite3";
import os from "node:os";

const db = new Database("oficina.db");
db.exec(`
  CREATE TABLE IF NOT EXISTS ordens (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    cliente TEXT NOT NULL,
    aparelho TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'aberta',
    criado_em TEXT NOT NULL DEFAULT (datetime('now'))
  )
`);

const app = express();
app.use(express.json());

app.get("/api/ordens", (req, res) => {
  const { status } = req.query;
  const linhas = status
    ? db.prepare("SELECT * FROM ordens WHERE status = ?").all(status) // ✅ parametrizado
    : db.prepare("SELECT * FROM ordens ORDER BY id DESC").all();
  res.json(linhas);
});

app.post("/api/ordens", (req, res) => {
  const { cliente, aparelho } = req.body ?? {};
  if (typeof cliente !== "string" || typeof aparelho !== "string" || !cliente || !aparelho) {
    return res.status(400).json({ erro: "cliente e aparelho são obrigatórios" });
  }
  const { lastInsertRowid } = db
    .prepare("INSERT INTO ordens (cliente, aparelho) VALUES (?, ?)")
    .run(cliente, aparelho);
  res.status(201).json({ id: Number(lastInsertRowid), cliente, aparelho, status: "aberta" });
});

// Página de status do servidor caseiro
app.get("/api/status", (req, res) => {
  res.json({
    host: os.hostname(),
    uptimeHoras: +(os.uptime() / 3600).toFixed(1),
    carga: os.loadavg(), // no Windows retorna [0, 0, 0]
    memoriaLivreMB: Math.round(os.freemem() / 1024 / 1024),
    memoriaTotalMB: Math.round(os.totalmem() / 1024 / 1024),
  });
});

const PORTA = process.env.PORT ?? 3000;
app.listen(PORTA, () => console.log(`API em http://localhost:${PORTA}`));
```

> 💡 A partir do Express 5, erros lançados dentro de rotas `async` são encaminhados automaticamente para o tratador de erros. Prefere Fastify? A mesma API fica com `app.get("/api/ordens", async (req) => {...})` e `await app.listen({ port: 3000, host: "0.0.0.0" })`.

💻 **Exemplo: SQL injection — o erro e a correção**
```js
// ❌ NUNCA: se busca = "' OR '1'='1", retorna todos os clientes
db.prepare(`SELECT * FROM clientes WHERE nome = '${busca}'`).all();

// ✅ SEMPRE: o valor vai separado do comando
db.prepare("SELECT * FROM clientes WHERE nome = ?").all(busca);

// ✅ Com PostgreSQL (pacote pg) a ideia é a mesma, com $1, $2...
await pool.query("SELECT * FROM clientes WHERE nome = $1", [busca]);
```

💻 **Exemplo: senha com hash e cookie seguro**
```js
import bcrypt from "bcrypt";

const hash = await bcrypt.hash(senhaDigitada, 12);        // no cadastro
const confere = await bcrypt.compare(senhaDigitada, hash); // no login

// httpOnly: JS da página não lê (mitiga XSS) · secure: só HTTPS · sameSite: ajuda contra CSRF
res.cookie("sessao", idDaSessao, { httpOnly: true, secure: true, sameSite: "lax", maxAge: 8 * 3600 * 1000 });
```

💻 **Exemplo: testes com Vitest e Playwright**
```js
// resistor.test.js
import { describe, it, expect } from "vitest";
import { decodificarResistor } from "./resistor.js";

describe("decodificarResistor", () => {
  it("lê 1 kΩ com 4 faixas", () => {
    expect(decodificarResistor(["marrom", "preto", "vermelho", "dourado"]).ohms).toBe(1000);
  });
  it("rejeita cor inválida", () => {
    expect(() => decodificarResistor(["rosa", "preto", "vermelho"])).toThrow();
  });
});
```

```js
// e2e/orcamento.spec.js
import { test, expect } from "@playwright/test";

test("cliente consegue pedir orçamento", async ({ page }) => {
  await page.goto("http://localhost:5173/");
  await page.getByLabel("Aparelho").fill("Galaxy S20");
  await page.getByLabel("Defeito").fill("Não carrega");
  await page.getByRole("button", { name: "Enviar" }).click();
  await expect(page.getByText("Galaxy S20")).toBeVisible();
});
```

💻 **Exemplo: deploy no servidor caseiro / Oracle Always Free**
```bash
# No servidor (Ubuntu/Debian), como usuário comum com sudo
sudo apt update && sudo apt install -y nginx
npm install -g pm2
pm2 start server.js --name oficina-api
pm2 startup     # mostra um comando para rodar com sudo e iniciar no boot
pm2 save
```

```nginx
# /etc/nginx/sites-available/oficina
server {
    listen 80;
    server_name oficina.seudominio.com;

    location / {
        root /var/www/oficina;           # build do React (dist/)
        try_files $uri /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

> ⚠️ Na Oracle Cloud, além do firewall do Linux, é preciso liberar a porta na **Security List** da VCN no painel. É a causa nº 1 de "configurei tudo e não abre".

🕹️ **Missão "Sistema da Oficina Full Stack":** junte tudo: o painel React do Nível 5 agora consome sua API Node com banco SQLite (ou PostgreSQL). Tenha login do técnico (senha com hash, cookie `HttpOnly`), CRUD completo de ordens de serviço, histórico de mudanças de status e uma página pública **"Consulte sua OS"** em que o cliente digita o número + telefone e vê o status. Escreva testes Vitest para regras de negócio e um teste Playwright do fluxo principal. Publique no seu PC velho ou na Oracle Always Free com Nginx + HTTPS. Adicione a rota `/status` mostrando CPU, memória e uptime do servidor.

🔌 **Conexão com embarcados:** o mesmo servidor Node que guarda ordens de serviço pode receber leituras de sensores (`POST /api/leituras`) vindas de um ESP32, gravar no banco e mostrar gráficos. Esse é o esqueleto de qualquer sistema IoT: **dispositivo → API → banco → painel**. E as regras de segurança valem em dobro: dispositivo IoT com senha padrão e API sem autenticação é porta de entrada para invasão.

✅ **Checkpoint:** sua aplicação passa por: teste de SQL injection no campo de busca, tentativa de XSS num campo de texto (`<img src=x onerror=alert(1)>` precisa aparecer como texto), acesso a rota protegida sem login (deve dar 401), e todos os testes verdes.

🏅 **Conquista:** *Full Stack de Bancada*

---

## 🚀 Nível 7 — Avançadíssimo: Performance, Tempo Real, Arquitetura e Web + Hardware  `+1500 XP`

🎯 **Objetivo:** dominar o que separa o pleno do sênior: performance medida, apps instaláveis e offline, comunicação em tempo real, paralelismo, internals do Node, arquitetura, CI/CD e a fronteira entre navegador e hardware.

📚 **Tópicos — Performance e PWA**
- [ ] Core Web Vitals: **LCP** (carregamento, meta ≤ 2,5 s), **INP** (resposta à interação, ≤ 200 ms), **CLS** (estabilidade visual, ≤ 0,1)
- [ ] Imagens modernas (`AVIF`/`WebP`), `loading="lazy"`, `width`/`height` definidos
- [ ] Code splitting com `import()` dinâmico, `React.lazy`; cache HTTP (`Cache-Control`, `ETag`) e compressão no Nginx
- [ ] PWA: Web App Manifest + Service Worker = app instalável e offline; estratégias *cache first*, *network first*, *stale-while-revalidate*

📚 **Tópicos — Tempo real e paralelismo**
- [ ] WebSockets (bidirecional) e Server-Sent Events (servidor → cliente)
- [ ] Web Workers no navegador e `worker_threads` no Node: tirar processamento pesado da thread principal
- [ ] Event loop do Node: fases (timers, poll, check), `setImmediate`, `process.nextTick`, libuv e o pool de threads
- [ ] Streams no Node (ler arquivos grandes sem estourar memória)

📚 **Tópicos — Arquitetura e entrega**
- [ ] Camadas (rotas → serviços → repositórios), SOLID e *clean code* com bom senso
- [ ] Monólito modular vs microsserviços (comece monólito!); filas e mensageria (Redis, RabbitMQ, MQTT)
- [ ] Observabilidade: logs, métricas, *health checks*
- [ ] CI/CD com GitHub Actions; monorepos (npm workspaces) e versionamento semântico

📚 **Tópicos — Web conversando com hardware 🔌**
- [ ] **Web Serial API**: ler a serial de um Arduino/ESP32 direto do Chrome/Edge, sem instalar nada
- [ ] **WebUSB**: falar com dispositivos USB (atualização de firmware pelo navegador)
- [ ] **Web Bluetooth**: ler sensores BLE (batimentos, bateria, temperatura)
- [ ] **MQTT via WebSocket**: o protocolo padrão de IoT, consumido direto no navegador com `mqtt.js`
- [ ] Dashboards IoT em tempo real (gráficos com Chart.js, alertas)
- [ ] Node.js no **Raspberry Pi**: servidor local, coleta de sensores, painel na rede de casa
- [ ] Interfaces web servidas por **microcontroladores (ESP32)**: HTML enxuto gravado na flash
- [ ] Curiosidade: **Espruino** (JS rodando no próprio microcontrolador) e **Johnny-Five** (controlar Arduino via Node)
- [ ] ⚠️ Essas APIs exigem HTTPS (ou `localhost`) e gesto do usuário (clique); Web Serial, WebUSB e Web Bluetooth funcionam em navegadores baseados em Chromium

💻 **Exemplo: Service Worker com cache offline**
```js
// sw.js
const CACHE = "oficina-v1";
const ARQUIVOS = ["/", "/index.html", "/style.css", "/app.js"];

self.addEventListener("install", (e) => {
  e.waitUntil(caches.open(CACHE).then((c) => c.addAll(ARQUIVOS)));
});

// Cache first: responde do cache, senão vai à rede
self.addEventListener("fetch", (e) => {
  if (e.request.method !== "GET") return;
  e.respondWith(caches.match(e.request).then((r) => r ?? fetch(e.request)));
});

// app.js: if ("serviceWorker" in navigator) navigator.serviceWorker.register("/sw.js");
```

💻 **Exemplo: WebSocket — servidor Node e cliente**
```js
// ws-server.js  (npm install ws)
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ port: 8080 });
wss.on("connection", (socket) => {
  socket.on("message", (dados) => {
    for (const cliente of wss.clients) { // broadcast para todos os conectados
      if (cliente.readyState === cliente.OPEN) cliente.send(dados.toString());
    }
  });
});

// no navegador
const ws = new WebSocket("ws://localhost:8080");
ws.addEventListener("message", (e) => console.log("chegou:", JSON.parse(e.data)));
ws.addEventListener("open", () => ws.send(JSON.stringify({ tipo: "os-atualizada", id: 42 })));
```

💻 **Exemplo: Web Worker para cálculo pesado (sem travar a tela)**
```js
// worker.js
self.onmessage = ({ data: amostras }) => {
  self.postMessage(amostras.reduce((a, b) => a + b, 0) / amostras.length);
};
// main.js
const worker = new Worker(new URL("./worker.js", import.meta.url), { type: "module" });
worker.onmessage = ({ data: media }) => console.log("média:", media.toFixed(3), "V");
worker.postMessage(Array.from({ length: 1_000_000 }, () => Math.random() * 3.3));
```

💻 **Exemplo: Web Serial — lendo um Arduino/ESP32 no navegador**
```js
// Precisa ser disparado por um clique e rodar em HTTPS ou localhost (Chrome/Edge)
document.querySelector("#conectar").addEventListener("click", async () => {
  if (!("serial" in navigator)) return alert("Use Chrome ou Edge para Web Serial.");
  const porta = await navigator.serial.requestPort();
  await porta.open({ baudRate: 115200 });
  const leitor = porta.readable.pipeThrough(new TextDecoderStream()).getReader();
  try {
    while (true) {
      const { value, done } = await leitor.read();
      if (done) break;
      document.querySelector("#log").textContent += value;
    }
  } finally {
    leitor.releaseLock();
  }
});
```

💻 **Exemplo: Web Bluetooth — nível de bateria de um dispositivo BLE**
```js
// Também precisa rodar dentro de um handler de clique
const dispositivo = await navigator.bluetooth.requestDevice({ filters: [{ services: ["battery_service"] }] });
const servidor = await dispositivo.gatt.connect();
const servico = await servidor.getPrimaryService("battery_service");
const caracteristica = await servico.getCharacteristic("battery_level");
const valor = await caracteristica.readValue(); // DataView
console.log(`Bateria: ${valor.getUint8(0)}%`);
```

💻 **Exemplo: dashboard IoT com MQTT via WebSocket**
```js
// npm install mqtt  (no broker Mosquitto, habilite um listener com "protocol websockets")
import mqtt from "mqtt";

const cliente = mqtt.connect("ws://192.168.0.10:9001");
cliente.on("connect", () => cliente.subscribe("oficina/bancada1/#"));
cliente.on("message", (topico, payload) => {
  const leitura = JSON.parse(payload.toString()); // ex.: {"temp": 41.2}
  if (topico.endsWith("/temperatura") && leitura.temp > 60) console.warn("Estação de solda superaquecendo!");
});
cliente.publish("oficina/bancada1/exaustor", JSON.stringify({ ligar: true }));
```

💻 **Exemplo: ESP32 servindo JSON para sua página (Arduino/C++)**
```cpp
#include <WiFi.h>
#include <WebServer.h>

WebServer server(80);

void handleStatus() {
  String json = "{\"adc\":" + String(analogRead(34)) + ",\"uptime\":" + String(millis() / 1000) + "}";
  server.sendHeader("Access-Control-Allow-Origin", "*"); // libera CORS para sua página
  server.send(200, "application/json", json);
}

void setup() {
  WiFi.begin("SUA_REDE", "SUA_SENHA");
  while (WiFi.status() != WL_CONNECTED) delay(500);
  server.on("/api/status", handleStatus);
  server.begin();
}

void loop() { server.handleClient(); }
```
```js
// Na sua página: consulta o ESP32 a cada 2 segundos
setInterval(async () => {
  const r = await fetch("http://192.168.0.50/api/status");
  const { adc } = await r.json();
  document.querySelector("#tensao").textContent = ((adc / 4095) * 3.3).toFixed(2) + " V";
}, 2000);
```

> ⚠️ Página em HTTPS não consegue buscar `http://` (conteúdo misto). Para testar, sirva sua página localmente (`http://localhost`) ou direto do próprio ESP32.

💻 **Curiosidade: JavaScript dentro do hardware** — no Espruino o JS roda *no* microcontrolador; no Johnny-Five o Node no PC controla um Arduino com firmware StandardFirmata:
```js
import five from "johnny-five";
const placa = new five.Board();
placa.on("ready", () => new five.Led(13).blink(500)); // o "Hello World" do hardware
```

💻 **Exemplo: CI com GitHub Actions**
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  testes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

🕹️ **Missão final "Bancada Conectada":** construa um **dashboard IoT de bancada** como PWA instalável:
1. Um ESP32 (real ou simulado no [Wokwi](https://wokwi.com/), gratuito) publica temperatura e tensão via MQTT.
2. Um broker Mosquitto e um serviço Node no seu servidor caseiro / Raspberry Pi / Oracle gravam as leituras no banco.
3. O painel React mostra gráficos em tempo real via WebSocket, dispara alerta acima de um limite e funciona offline mostrando os últimos dados.
4. Um botão "Conectar via USB" usa Web Serial para ler o dispositivo direto pelo cabo, sem rede.
5. Lighthouse com 90+ em Performance, Acessibilidade e Boas Práticas; CI no GitHub Actions rodando lint, testes e build a cada push.

🔌 **Conexão com embarcados:** este nível é literalmente a interface entre os dois mundos. Muitas empresas de hardware (automação, energia solar, telemetria, equipamentos médicos) precisam de devs que entendem **os dois lados do cabo**. Seu passado em assistência técnica, somado a esta trilha, vira um diferencial raro em vagas remotas de IoT.

✅ **Checkpoint:** explique, com um diagrama seu, o caminho de uma leitura do sensor até o pixel na tela (ADC → firmware → Wi-Fi → MQTT → Node → banco → WebSocket → React → DOM), e onde estão os pontos de falha e de segurança.

🏅 **Conquista:** *Engenheiro de Duas Pontas* 🏆

---

## 📦 Projetos de portfólio por nível

| Nível | Projeto | Tecnologias | Onde publicar |
|---|---|---|---|
| 0 | Relatório "Raio-X do site" | DevTools, curl | README no GitHub |
| 1 | Site da assistência técnica | HTML, CSS, a11y | GitHub Pages |
| 2 | Calculadora de bancada (Ohm, resistores, divisor de tensão) | JS puro | GitHub Pages |
| 3 | Balcão digital de orçamentos | DOM, eventos, localStorage | GitHub Pages |
| 4 | Cadastro com CEP + catálogo de peças | fetch, async/await, módulos | Netlify ou Vercel |
| 5 | Painel kanban de ordens de serviço | Vite, React, TypeScript, ESLint | Vercel |
| 6 | Sistema da oficina full stack + página de status do servidor | Node, Express, SQLite/PostgreSQL, Vitest, Playwright, Nginx, PM2 | Servidor caseiro ou Oracle Always Free |
| 7 | Bancada Conectada (dashboard IoT PWA) | MQTT, WebSocket, Web Serial, PWA, GitHub Actions | Servidor próprio + GitHub |

> 💼 **Dica de carreira:** em cada README, escreva o *problema real* que o projeto resolve ("na assistência, perdíamos OS em papel..."). Recrutador lembra de história, não de lista de tecnologias.

---

## 📚 Recursos gratuitos

| Categoria | Links |
|---|---|
| 📖 Referência | [MDN Web Docs pt-BR](https://developer.mozilla.org/pt-BR/) (a "bíblia" de HTML, CSS e JS) · [MDN JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript) · [javascript.info em português](https://pt.javascript.info/) · [web.dev](https://web.dev/) · [Can I use](https://caniuse.com/) · [Eloquent JavaScript](https://eloquentjavascript.net/) (livro grátis) |
| 🎓 Cursos e trilhas | [Curso em Vídeo](https://www.cursoemvideo.com/) (começo, em português) · [freeCodeCamp](https://www.freecodecamp.org/) (certificações) · [The Odin Project](https://www.theodinproject.com/) (full stack JS por projetos) · [roadmap.sh Frontend](https://roadmap.sh/frontend) · [roadmap.sh Backend](https://roadmap.sh/backend) |
| 🐸 Jogos de CSS | [Flexbox Froggy](https://flexboxfroggy.com/#pt-br) · [Grid Garden](https://cssgridgarden.com/#pt-br) |
| 🧰 Ferramentas | [Node.js](https://nodejs.org/) · [npm](https://docs.npmjs.com/) · [Vite](https://vite.dev/) · [ESLint](https://eslint.org/) · [Prettier](https://prettier.io/) · [TypeScript](https://www.typescriptlang.org/docs/) |
| ⚛️ Front-end | [React](https://react.dev/) · [Vue](https://vuejs.org/) · [Svelte](https://svelte.dev/) |
| 🗄️ Back-end e banco | [Express](https://expressjs.com/) · [Fastify](https://fastify.dev/) · [PostgreSQL](https://www.postgresql.org/docs/) · [SQLite](https://www.sqlite.org/docs.html) |
| 🧪 Testes e CI | [Vitest](https://vitest.dev/) · [Playwright](https://playwright.dev/) · [GitHub Actions](https://docs.github.com/pt/actions) |
| 🚢 Deploy | [GitHub Pages](https://pages.github.com/) · [PM2](https://pm2.keymetrics.io/) · [Nginx](https://nginx.org/en/docs/) · [Docker](https://docs.docker.com/) · [Let's Encrypt](https://letsencrypt.org/pt-br/) · [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/) |
| 🔐 Segurança | [OWASP Top 10](https://owasp.org/www-project-top-ten/) · [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) |
| 🔌 Web + hardware | [Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API) · [Web Bluetooth API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API) · [WebUSB API](https://developer.mozilla.org/en-US/docs/Web/API/WebUSB_API) · [MQTT.org](https://mqtt.org/) · [Eclipse Mosquitto](https://mosquitto.org/) · [Wokwi](https://wokwi.com/) (simulador de ESP32) · [Random Nerd Tutorials](https://randomnerdtutorials.com/) · [Espruino](https://www.espruino.com/) · [Johnny-Five](https://johnny-five.io/) |
| 🌐 APIs para treinar | [ViaCEP](https://viacep.com.br/) · [JSONPlaceholder](https://jsonplaceholder.typicode.com/) |

---

## ➡️ Próximo passo

Você agora domina a web de ponta a ponta e já colocou o pé no mundo do hardware com Web Serial, MQTT e ESP32. O próximo passo é descer até o silício: entender microcontroladores, C/C++, MicroPython, protocolos (UART, I²C, SPI), RTOS e como projetar o firmware que alimenta os painéis que você aprendeu a construir.

👉 **Siga para a [Trilha 04 — Sistemas Embarcados](04-embarcados.md)**

> 🔧 *"Quem conserta placa entende o hardware. Quem programa para web entende o usuário. Quem faz os dois constrói o produto inteiro."*
