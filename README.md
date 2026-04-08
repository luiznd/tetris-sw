# ⭐ Star Wars Tetris - Death Star Edition

> *"May the Force be with your high score!"* 🌌

Um jogo **Tetris** temático imersivo baseado no universo de **Star Wars**, desenvolvido em **HTML, CSS e JavaScript** com renderização 3D via **Three.js**. Destrua linhas, viaje por 10 planetas icônicos, desbloqueie bordas temáticas e celebre sua vitória com o C-3PO!

---

## 🚀 Funcionalidades

### 🎮 Gameplay
- ✅ Motor Tetris completo com **7 tetrominós** e rotação inteligente (wall kicks)
- 👻 **Ghost Piece**: visualização em tempo real de onde a peça vai cair
- ⚡ **Hard Drop** (`Espaço`) e **Soft Drop** (`↓`)
- 🔄 Sistema de **Combos** com multiplicador de pontos
- 🔮 **Poder da Força** (`F`): remove a linha mais baixa (custa 50% de energia)
- ⏸️ **Pausa** (`P`) e botão de **Reinício** visível durante a partida

### 🌌 Cenário 3D (Three.js)
- 🌑 **Estrela da Morte** procedural com painéis de superfície e superlaser animado
- 🛸 **TIE Fighters** e **X-Wings** em órbita dinâmica
- 🌌 Campo estelar com 5000 estrelas e nebulosa com rotação suave

### 🎨 Temas por Fase
- 🎨 **Bordas dinâmicas** que mudam de cor conforme o planeta atual
- 📜 Citações icônicas de **Darth Vader** e personagens exibidas a cada fase
- 🤖 **Tela de Vitória** com C-3PO animado (CSS puro) ao completar as 10 fases

### 🔊 Áudio Sintetizado
- Sons gerados em tempo real via **Web Audio API** (sem arquivos `.mp3` externos)
- Efeitos: movimento, rotação, drop, lightsaber, explosão, combo, level up, vitória e game over

### 💾 Progresso & Histórico
- 📊 Salva automaticamente no `localStorage` do navegador
- 📥 **Exporta histórico completo** para arquivo `.txt` formatado
- 🗑️ Opção de limpar histórico diretamente na interface

---

## 🕹️ Como Jogar

### Controles (Teclado)
| Tecla | Ação |
|-------|------|
| `←` `→` | Mover peça |
| `↑` | Rotacionar |
| `↓` | Acelerar queda (Soft Drop) |
| `Espaço` | Queda Instantânea (Hard Drop) |
| `F` | Usar Poder da Força (limpa 1 linha) |
| `P` | Pausar / Continuar |

### Controles (Touch / Mobile)
- 👆 **Toque rápido**: Rotacionar
- 👈👉 **Deslizar lateral**: Mover esquerda/direita
- 👇 **Deslizar para baixo**: Queda rápida / instantânea

---

## 🌍 Fases & Planetas

| Fase | Planeta | Cor da Borda | Linhas Necessárias | Velocidade |
|:----:|:--------|:-------------|:------------------:|:-----------|
| 1 | 🏜️ Tatooine | 🟡 Amarelo Ouro | 5 | Lenta |
| 2 | ❄️ Hoth | 🔵 Azul Gelo | 10 | Moderada |
| 3 | 🐸 Dagobah | 🟢 Verde Pântano | 15 | Moderada+ |
| 4 | ☁️ Cloud City | 🟣 Lilás | 20 | Rápida |
| 5 | 🌲 Endor | 🌿 Verde Floresta | 25 | Rápida+ |
| 6 | 🏙️ Coruscant | 🩷 Rosa Neon | 30 | Muito Rápida |
| 7 | 🌋 Mustafar | 🔴 Lava | 35 | Extrema |
| 8 | 🌍 Alderaan | ❄️ Ciano | 40 | Insana |
| 9 | 🌙 Yavin IV | 🟠 Laranja | 45 | Caótica |
| 10| 💀 Death Star II | 🩸 Vermelho Sith | 50 | Máxima |

---

## 🛠️ Tecnologias Utilizadas

- `HTML5` + `CSS3` (Animações, Flexbox, Transições, Variáveis)
- `JavaScript ES6+` (Lógica do jogo, Web Audio API, LocalStorage, Canvas 2D)
- `Three.js` (Renderização 3D em background via CDN)
- `Canvas API` (Renderização 2D do tabuleiro e peças)

---

## 📦 Como Executar

Não é necessário instalação, bundler ou servidor local.

1. Baixe ou copie o arquivo `index.html`
2. Abra diretamente no seu navegador (Chrome, Firefox, Edge, Safari)
3. Clique em **"🚀 Iniciar Missão"** e que a Força esteja com você!

> ⚠️ **Nota:** Para melhor experiência, use em tela cheia (`F11`) e com o áudio do navegador ativado. O Three.js é carregado via CDN, sendo necessário conexão com a internet na primeira execução.

---

## 📄 Formato de Exportação de Score (`.txt`)

O arquivo gerado pelo botão **"💾 Salvar TXT"** contém:
```text
========================================
    STAR WARS TETRIS - SCORE HISTORY
    Death Star Edition
========================================

Exported: 10/10/2024, 14:30:00

# | Data | Fase | Linhas | Pontos
----------------------------------------
  1 | 10/10/2024, 14:25:12 | Fase 5 |     25 |   12450
----------------------------------------
Total de partidas: 1
Melhor pontuação: 12450 (Fase 5)
Total de linhas: 25
========================================
May the Force be with you!
```

---

## ⚖️ Aviso Legal

Este é um projeto **fan-made** criado exclusivamente para fins educacionais e de entretenimento. Não possui afiliação, endosso ou vínculo com a **Lucasfilm Ltd.**, **Disney** ou qualquer detentor dos direitos da franquia Star Wars. Todos os elementos visuais, sonoros e temáticos são recriados programaticamente via código.

---

## 🤝 Contribuições & Ideias Futuras

Sinta-se livre para melhorar, adaptar ou bifurcar o projeto! Sugestões de expansão:
- 🎵 Adicionar trilha sonora temática (ex: Imperial March via WebMIDI)
- 🌐 Modo multiplayer local (sincronizado via WebRTC)
- 📱 Otimização de performance e controles hapticos para mobile
- 🎨 Novos temas visuais (Trilogia Sequel, Rogue One, Mandaloriano)
- 🏆 Leaderboard online com Firebase/Supabase

---

**Feito com ⭐, ☕ e a Força.**  
*Projeto open-source para a comunidade de devs e fãs de Star Wars.* 🕊️