# 🧬 Receita para recriar: Maikon Caldeira — Aplicativos

_Gerada sem IA, lendo 38 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** Maikon Caldeira — Aplicativos
- **Partes de código:** 10 (10 tela, 0 logica, 0 servidor, 0 dados, 0 estilo)
- **Tem servidor (rotas /api):** não — dá para ser só HTML
- **Peças de fora (bibliotecas):** nenhuma

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-1.js            ← 🧪 Laboratório HTML — ♻️ Restaurador Universal v21/11-A (era 1.html)
js/15-2.js            ← 🧹 Faxina SK — ♻️ Restaurador Universal v21/11-A (era 2.html)
js/20-3.js            ← Restaurador Universal — ♻️ Restaurador Universal v21/11-A (era 3.html)
js/25-4.js            ← Comparador de Versões — ⚖️ Comparador de Versões (era 4.html)
js/30-5.js            ← Laboratório HTML — Advocacia Previdenciária (era 5.html)
js/35-6.js            ← Comparador Jurídico Profissional v2.0 — Comparador Jurídico Profission (era 6.html)
js/40-7.js            ← Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar (era 7.html)
js/45-8.js            ← Corretor de Tela — Anti-Esticamento — 🔧 Corretor Anti-Esticamento (era 8.html)
js/50-hub.js          ← codigos-numerados-2026-12-08 (2) — codigos-numerados-2026-12-08 (2) (era hub.html)
js/55-inicio.js       ← Maikon Caldeira — Aplicativos — MAIKON CALDEIRA (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `1.html` | `js/10-1.js` | tela | 🧪 Laboratório HTML — ♻️ Restaurador Universal v21/11-A | main.tsx |
| 2 | `2.html` | `js/15-2.js` | tela | 🧹 Faxina SK — ♻️ Restaurador Universal v21/11-A | — |
| 3 | `3.html` | `js/20-3.js` | tela | Restaurador Universal — ♻️ Restaurador Universal v21/11-A | — |
| 4 | `4.html` | `js/25-4.js` | tela | Comparador de Versões — ⚖️ Comparador de Versões | — |
| 5 | `5.html` | `js/30-5.js` | tela | Laboratório HTML — Advocacia Previdenciária | — |
| 6 | `6.html` | `js/35-6.js` | tela | Comparador Jurídico Profissional v2.0 — Comparador Jurídico Profissional v2.0 | — |
| 7 | `7.html` | `js/40-7.js` | tela | Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar | ,  |
| 8 | `8.html` | `js/45-8.js` | tela | Corretor de Tela — Anti-Esticamento — 🔧 Corretor Anti-Esticamento | — |
| 9 | `hub.html` | `js/50-hub.js` | tela | codigos-numerados-2026-12-08 (2) — codigos-numerados-2026-12-08 (2) | hub.webmanifest, favicon.ico, icon.svg, apple-touch-icon.png |
| 10 | `index.html` | `js/55-inicio.js` | tela | Maikon Caldeira — Aplicativos — MAIKON CALDEIRA | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "Maikon Caldeira — Aplicativos" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-1.js` (era `1.html`, 937 linhas)

```text
Crie js/10-1.js. Ele faz: 🧪 Laboratório HTML — ♻️ Restaurador Universal v21/11-A.
No app original ele tinha estas funções/partes: esc, msg, nome, resumo, marcar, naFonte, noPalco, palco, textoLimpo, carregar, montarParaVer, ler, mostrar, destacar, tirarRealce, ligarToque, alvoDe, bloqueia.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, https://api.anthropic.com/v1/messages. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-2.js` (era `2.html`, 637 linhas)

```text
Crie js/15-2.js. Ele faz: 🧹 Faxina SK — ♻️ Restaurador Universal v21/11-A.
No app original ele tinha estas funções/partes: desligar, rol.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-3.js` (era `3.html`, 646 linhas)

```text
Crie js/20-3.js. Ele faz: Restaurador Universal — ♻️ Restaurador Universal v21/11-A.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-4.js` (era `4.html`, 391 linhas)

```text
Crie js/25-4.js. Ele faz: Comparador de Versões — ⚖️ Comparador de Versões.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-5.js` (era `5.html`, 844 linhas)

```text
Crie js/30-5.js. Ele faz: Laboratório HTML — Advocacia Previdenciária.
No app original ele tinha estas funções/partes: separar, ler, cssDosAjustes, regra, completo, guardar, caminho, limpo, info, marcar, pagina, quemE, hex, transparente, num, montar, carregar, enviar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-6.js` (era `6.html`, 977 linhas)

```text
Crie js/35-6.js. Ele faz: Comparador Jurídico Profissional v2.0 — Comparador Jurídico Profissional v2.0.
No app original ele tinha estas funções/partes: init, switchTab, setupDragDrop, loadZip, loadZipFile, normalPath, compareZips, renderList, showDiff, diffLines, esc, analyzeProject, analisarProjeto, analyzeComparison, renderAnalysis, populateFileSelector, showSideBySide, setupAutoSave.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-7.js` (era `7.html`, 357 linhas)

```text
Crie js/40-7.js. Ele faz: Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar.
No app original ele tinha estas funções/partes: esc, texto, frasesJS, pulaTexto, fecha, usaNome, analisar, abrirArquivos, pintarLista, cam, escolherCodigo, renderVista, guardarPasso, mudou, elAtual, lerValores, elDoCaminho, descreve.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-8.js` (era `8.html`, 429 linhas)

```text
Crie js/45-8.js. Ele faz: Corretor de Tela — Anti-Esticamento — 🔧 Corretor Anti-Esticamento.
No app original ele tinha estas funções/partes: carregarArquivo, analisarECorrigir, injetarNoStyle, log, limparLog, copiarCorrigido, baixarCorrigido, setStatus, formatarTamanho.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-hub.js` (era `hub.html`, 81 linhas)

```text
Crie js/50-hub.js. Ele faz: codigos-numerados-2026-12-08 (2) — codigos-numerados-2026-12-08 (2).
No app original ele tinha estas funções/partes: rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-inicio.js` (era `index.html`, 148 linhas)

```text
Crie js/55-inicio.js. Ele faz: Maikon Caldeira — Aplicativos — MAIKON CALDEIRA.
No app original ele tinha estas funções/partes: lerInfo, procurar, pintar, abrir, fechar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-1.js, js/15-2.js, js/20-3.js, js/25-4.js, js/30-5.js, js/35-6.js, js/40-7.js, js/45-8.js, js/50-hub.js, js/55-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
