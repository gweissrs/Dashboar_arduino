# SmartClass IoT

Painel de apresentação e monitoramento em tempo real de temperatura e umidade de sala de aula, feito com Arduino UNO + sensor DHT11. Projeto da disciplina de IoT — Técnico em TI, SESI SENAI, 2026. Autor: Guilherme Weiss.

Tudo em um único arquivo: [`index.html`](index.html) (HTML + CSS + JavaScript puros, sem frameworks, sem build, sem `npm`).

## Como abrir o site

A leitura da porta serial usa a **Web Serial API**, que só funciona em um **contexto seguro** (`https://` ou `localhost`). Abrir o arquivo direto com duplo clique (`file://`) normalmente **bloqueia** essa API — o site abre e as seções de apresentação funcionam normalmente, mas o botão "Conectar Arduino" pode não funcionar.

Para garantir que tudo funcione, sirva a pasta com um servidor local simples. Escolha uma opção:

**Com Python (já vem instalado na maioria dos PCs da escola):**
```bash
cd "sa de Iot"
python -m http.server 8000
```
Depois abra `http://localhost:8000` no navegador.

**Com Node (se tiver instalado):**
```bash
npx serve .
```

**Com a extensão "Live Server" do VS Code:**
Clique com o botão direito em `index.html` → "Open with Live Server".

## Como conectar o Arduino

1. Grave no Arduino UNO um sketch que leia o DHT11 e envie pela Serial, a 9600 baud, uma linha a cada 2 segundos no formato:
   ```
   26.4;58;ATENCAO
   ```
   `temperatura;umidade;status`, sempre terminando em quebra de linha (`\n`). O status deve ser exatamente `CONFORTAVEL`, `ATENCAO` ou `CRITICO`.
2. **Feche o Monitor Serial do Arduino IDE** (ou qualquer outro programa que esteja usando a porta) — só um programa por vez pode acessar a porta serial. Se a conexão falhar, essa é a causa mais comum, e o próprio painel avisa isso na tela.
3. Conecte o Arduino ao computador por USB.
4. No site, clique em **"Conectar Arduino"**, selecione a porta correspondente na janela do navegador e autorize o acesso.
5. Os dados começam a aparecer automaticamente no painel assim que a primeira linha válida chega.
6. Para exportar as leituras da sessão em CSV (útil para o relatório ABNT), clique em **"Baixar CSV"**.
7. Para liberar a porta corretamente, clique em **"Desconectar"** antes de fechar a aba — isso evita que a porta fique travada e seja necessário reiniciar o navegador.

## Navegadores compatíveis

A Web Serial API é uma tecnologia recente e **não é um padrão universal**:

| Navegador | Funciona? |
|---|---|
| Google Chrome (desktop) | ✅ Sim |
| Microsoft Edge (desktop) | ✅ Sim |
| Firefox | ❌ Não |
| Safari | ❌ Não |
| Qualquer navegador em celular/tablet | ❌ Não |

Se o site for aberto em um navegador incompatível, o painel mostra um aviso explicando isso — não é um bug, é uma limitação da própria tecnologia.

## Risco estético assumido

Troquei o gráfico de linha genérico por um "registrador de fita" (strip chart) com fundo de papel milimetrado e traço em âmbar, imitando os antigos termo-higrógrafos de laboratório — porque o projeto é sobre instrumentação real, e a peça que mais fica na memória de quem visita deveria parecer um instrumento de medição, não um gráfico de planilha.
