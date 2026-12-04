# CuiaHeads Overpowered

**Jogo 2D de ação e combate em arena com sistema de buffs e animações customizadas, desenvolvido para a Game Jam Construct x CrazyGames.**

Projeto mantido sob a organização **Danton.org**, estruturado em **Construct 2** com assets próprios de arte 2D, animações de personagens, interface e efeitos sonoros.

> [!IMPORTANT]
> **Parâmetros do projeto:**
> - **Contexto:** Protótipo criado para a **Game Jam Construct x CrazyGames**.
> - **Organização:** [Danton-org](https://github.com/Danton-org)
> - **Status:** Protótipo jogável em Construct 2 (com sistema de buffs, contador visual, UI e animações de combate).

---

## Módulos e Funcionalidades

| Código | Frente | Diretório | Escopo Resumido |
| :--- | :--- | :--- | :--- |
| **M01** | **Lógica de Jogo & Buffs** | `Arquivos do Construct 2/Event sheets/` | Controle de combate, aplicação/contagem de buffs, correção de estados e fluxo das fases. |
| **M02** | **Cenas & Interface (UI)** | `Arquivos do Construct 2/Layouts/` | Layouts jogáveis, HUD de combate e contador de buffs em tela. |
| **M03** | **Arte & Animações 2D** | `Artes/` · `Arquivos do Construct 2/Animations/` | Sprites e animações dos personagens (incluindo Aisha) e elementos de arena. |
| **M04** | **Áudio & Feedback** | `sfx/` | Efeitos sonoros de combate e feedback de ações. |

---

## Stack Tecnológica

- **Engine:** **Construct 2 (`.caproj` / Event Sheets / Layouts)**
- **Assets:** **Sprites 2D, Animações quadro a quadro e Efeitos Sonoros (`sfx/`)**
- **Exportação Alvo:** **HTML5 / Web (CrazyGames)**

---

## Como Executar

### Pré-requisitos
- **Construct 2** instalado no Windows (para edição e preview direto do `.caproj`).

### Passo a passo
1. Clone o repositório e navegue até `Arquivos do Construct 2/`.
2. Abra o arquivo `New project.caproj` no **Construct 2**.
3. Execute o preview no navegador pelo próprio editor (`Run layout`) ou exporte para **HTML5 website**.

---

## Estrutura do Repositório

```text
CuiaHeads-Overpowered-Game/
├── Arquivos do Construct 2/
│   ├── Animations/            # Spritesheets e quadros de animação
│   ├── Event sheets/          # Lógica de combate, buffs e regras
│   ├── Files/                 # Arquivos auxiliares do projeto
│   ├── Layouts/               # Telas, arenas e UI
│   ├── Textures/              # Texturas e cenários
│   └── New project.caproj     # Projeto principal Construct 2
├── Artes/                     # Conceitos e artes 2D originais
├── sfx/                       # Efeitos sonoros
└── README.md                  # Visão geral do projeto
```
