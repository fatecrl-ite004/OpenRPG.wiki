# 🏗️ 4. Arquitetura e Tecnologias

## 4.1 Visão Geral da Arquitetura

Na entrega da **P2**, a arquitetura do **OpenRPG** foi aprimorada com a separação clara de papéis e fluxos de navegação:
* **Vitrine Neutra (`index.html`)**: Ponto de entrada independente, sem menus laterais ou vínculo de campanhas, roteando diretamente para a Área do Mestre ou do Jogador.
* **Área do Jogador (`jogador.html`)**: Aplicação standalone dedicada para gerenciar a ficha pessoal, inventário/mochila e dados vitais de forma isolada.
* **Área do Mestre (`mestre.html`, `fichas.html`, `combate.html`)**: Conjunto unificado de ferramentas para o narrador com gestão de campanhas, fichas com parâmetros customizados e simulação de combate tático.

```mermaid
flowchart TD
    subgraph Vitrine["Entrada / Vitrine (Acesso Neutro)"]
        IDX["🏠 Vitrine OpenRPG<br/>(index.html)"]
    end

    subgraph Jogador["Área do Jogador (Standalone)"]
        JOG["🗡️ Ficha do Jogador & Inventário<br/>(jogador.html)"]
    end

    subgraph Mestre["Área do Mestre (Suite Integrada)"]
        MST["👑 Painel do Mestre & Campanhas<br/>(mestre.html)"]
        FCH["📄 Fichas Parametrizáveis<br/>(fichas.html)"]
        CBT["⚔️ Simulação de Combate<br/>(combate.html)"]
    end

    subgraph Shared["Design System & Suporte Compartilhado"]
        CSS["🎨 style.css (Tokens de Design & Temas)"]
        CFG["⚙️ settings.js (Temas, Acessibilidade, Toasts & Áudio)"]
    end

    subgraph Persistencia["Armazenamento Local (Client-Side)"]
        LS_CAMP[("🎲 LocalStorage: Campanhas, Combatentes, Fichas e Notas")]
        LS_SOLO[("🗡️ LocalStorage: openrpg_jogador_ficha")]
        LS_CFG[("⚙️ LocalStorage: openrpg_settings")]
        LS_THM[("🎨 LocalStorage: openrpg_custom_theme")]
    end

    IDX -->|Entrar como Jogador| JOG
    IDX -->|Entrar como Mestre| MST
    MST <--> FCH
    MST <--> CBT
    FCH <--> CBT

    IDX -.-> Shared
    JOG -.-> Shared
    MST -.-> Shared
    FCH -.-> Shared
    CBT -.-> Shared

    MST <--> LS_CAMP
    FCH <--> LS_CAMP
    CBT <--> LS_CAMP
    JOG <--> LS_SOLO
    CFG <--> LS_CFG
    CFG <--> LS_THM
```

---

## 4.2 Stack Tecnológica

| Camada / Recurso | Tecnologia Empregada | Justificativa Técnica |
| :--- | :--- | :--- |
| **Estrutura** | **HTML5 Semântico** | Tags semânticas (`<aside>`, `<main>`, `<nav>`, `<header>`), garantindo clareza estrutural e acessibilidade nativa. |
| **Estilização & Temas** | **CSS3 Moderno & Custom Properties** | Sistema dinâmico de tokens CSS (`--bg-app`, `--bg-card`, `--accent`, `--border-color`), com injeção de variáveis em `:root`, suporte a background-image com overlay e layouts responsivos Flexbox/Grid. |
| **Comportamento** | **JavaScript (ES6+)** | Manipulação reativa de DOM, motor de temas e criador interativo com live preview, persistência local, sistema de notificações flutuantes (toasts) e Web Audio API / Speech Synthesis para dados. |
| **Acessibilidade** | **A11y Tokens & Web APIs** | Ajuste dinâmico de escala de texto, tipografia Lexend para dislexia, modo de alto contraste e cancelamento de animações. |
| **Persistência & Portabilidade** | **LocalStorage & JSON Blob** | Armazenamento cliente-side serializado com download e upload de arquivos `.json` estruturados. |

---

## 4.3 Modelo de Dados e Chaveamento LocalStorage

A aplicação assegura integridade total através de convenções de chaveamento específicas para cada domínio de dados:

```mermaid
erDiagram
    CAMPANHA ||--o{ COMBATENTE : "possui"
    CAMPANHA ||--o{ FICHA : "armazena"
    CAMPANHA ||--|| NOTAS_MESTRE : "contém"
    CAMPANHA ||--o{ PARAMETRO : "define campos para"
    
    JOGADOR_SOLO ||--o{ ATRIBUTO_SOLO : "possui"

    CAMPANHA {
        int id PK
        string nome
        string cenario
        string desc
    }

    COMBATENTE {
        int id PK
        string nome
        int vidaAtual
        int vidaMax
        int inic
        int ca
        string faccao
    }

    FICHA {
        int id PK
        string jogador
        string personagem
        int vida
        int iniciativa
        int defesa
        string mochila
        json dados
    }

    JOGADOR_SOLO {
        string jogador
        string personagem
        string classe
        int vida
        int vidaAtual
        int defesa
        int iniciativa
        string mochila
        string notas
    }
```

### Mapa de Chaves do LocalStorage Atualizado (P2):
* `openrpg_campanhas`: Vetor com todas as campanhas cadastradas.
* `openrpg_campanha_ativa`: Objeto com a campanha atualmente selecionada.
* `openrpg_jogador_ficha`: Ficha individual persistida do jogador na área standalone.
* `openrpg_settings`: Preferências gerais e de acessibilidade (tema ativo, escala de fonte, alto contraste, dislexia, áudio de dados e atalhos).
* `openrpg_custom_theme`: Definição do tema customizado criado pelo usuário (nome, variáveis CSS, imagem de fundo em DataURL/URL e opacidade do overlay).
* `openrpg_fichas_<id>`: Fichas vinculadas à campanha `<id>`.
* `openrpg_parametros_<id>`: Parâmetros customizados criados pelo mestre para a campanha `<id>`.
* `openrpg_gm_notes_<id>`: Anotações da campanha salvas automaticamente.
* `openrpg_combat_sim_<id>`: Estado completo do combate ativo (rodada, turno atual e combatentes).
* `openrpg_sidebar_collapsed`: Preferência de expansão do menu lateral.

---

[← Escopo e Requisitos](03-Escopo-e-Requisitos) | [Próximo: Módulos e Funcionalidades →](05-Modulos-e-Funcionalidades)
