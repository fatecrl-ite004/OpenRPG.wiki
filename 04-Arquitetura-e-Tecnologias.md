# 🏗️ 4. Arquitetura e Tecnologias

## 4.1 Visão Geral da Arquitetura

Na entrega da **P1**, a arquitetura do **OpenRPG** foi projetada visando máxima simplicidade, velocidade de inicialização e ausência de atrito de implantação. A solução opera como uma **Single-Device Web Application** estruturada em páginas estáticas interconectadas por uma folha de estilo unificada e um barramento de dados client-side padronizado.

```mermaid
flowchart TD
    subgraph Apresentacao["Camada de Apresentação (Interface)"]
        A["🏠 Início / Hub de Campanhas<br/>(index.html)"]
        B["⚔️ Sessão & Combate<br/>(combate.html)"]
        C["👑 Painel do Mestre<br/>(mestre.html)"]
        D["📄 Fichas de Personagem<br/>(fichas.html)"]
    end

    subgraph Estilo["Design System & Estilo"]
        CSS["🎨 Folha de Estilos Unificada (style.css)<br/>- CSS Custom Properties<br/>- Paleta Dark Mode<br/>- Flexbox & CSS Grid"]
    end

    subgraph Logica["Camada de Lógica & Estado (JavaScript Vanilla)"]
        JS["⚙️ Manipulação de DOM Reativa<br/>- Gestão de Eventos<br/>- Ordenação de Iniciativa<br/>- Cálculos de Status de Vida"]
    end

    subgraph Persistencia["Armazenamento Local (Client-Side)"]
        LS[("💾 Window LocalStorage<br/>- Campanhas Cadastradas<br/>- Campanha Ativa<br/>- Combatentes por Campanha<br/>- Jogadores por Campanha<br/>- Notas do GM por Campanha<br/>- Parâmetros e Fichas")]
    end

    A -.-> CSS
    B -.-> CSS
    C -.-> CSS
    D -.-> CSS

    A --> JS
    B --> JS
    C --> JS
    D --> JS

    JS <--> LS
```

---

## 4.2 Stack Tecnológica

| Camada / Recurso | Tecnologia Empregada | Justificativa Técnica |
| :--- | :--- | :--- |
| **Estrutura** | **HTML5 Semântico** | Utilização de tags semânticas (`<aside>`, `<main>`, `<nav>`, `<section>`), garantindo acessibilidade, SEO e clareza estrutural. |
| **Estilização** | **CSS3 Moderno** | Uso intensivo de Variáveis CSS (`--bg-app`, `--accent`, `--danger`), layouts modernos em CSS Grid e Flexbox, dispensando frameworks pesados como Bootstrap. |
| **Comportamento** | **JavaScript (ES6+)** | Lógica leve executada diretamente no interpretador do navegador (V8/SpiderMonkey), com funções puras de manipulação de arrays e DOM. |
| **Persistência** | **Web Storage (LocalStorage)** | Armazenamento de dados serializados em JSON com particionamento de chaves vinculadas ao ID da campanha selecionada. |
| **Identidade Visual** | **WebP Icon & Dark Tokens** | Gráficos compactados em formato WebP de alta fidelidade e paleta escura que reduz fadiga ocular. |

---

## 4.3 Modelo de Dados e Chaveamento LocalStorage

A aplicação assegura a integridade dos dados através de uma convenção estrita de prefixos e identificadores no armazenamento local:

```mermaid
erDiagram
    CAMPANHA ||--o{ COMBATENTE : "possui"
    CAMPANHA ||--o{ JOGADOR : "possui"
    CAMPANHA ||--o{ PARAMETRO : "define campos para"
    CAMPANHA ||--o{ FICHA : "armazena"
    CAMPANHA ||--|| NOTAS_MESTRE : "contém"

    CAMPANHA {
        int id PK
        string nome
        string cenario
        string desc
    }

    COMBATENTE {
        string nome
        int vidaAtual
        int vidaMax
        int inic
        int dor
        string arma1
        string arma2
        string arma3
        int muni1
        int max1
        int lim1
    }

    JOGADOR {
        int id PK
        string nome
        string classe
        int vidaMax
    }

    PARAMETRO {
        int id PK
        string nome
        string tipo
    }

    FICHA {
        int id PK
        string jogador
        json valoresParametros
    }

    NOTAS_MESTRE {
        string conteudoTexto
    }
```

### Mapa de Chaves do LocalStorage:
* `openrpg_campanhas`: Vetor com todas as campanhas cadastradas.
* `openrpg_campanha_ativa`: Objeto com a campanha atualmente em execução na sessão.
* `openrpg_sidebar_collapsed`: Armazena o estado visual do menu lateral (`true` ou `false`).
* `openrpg_personagens_<id>`: Lista de combatentes da campanha de identificador `<id>`.
* `openrpg_jogadores_<id>`: Lista de jogadores cadastrados no painel do mestre.
* `openrpg_gm_notes_<id>`: Conteúdo textual do bloco de anotações do mestre.
* `openrpg_parametros_<id>`: Definições de atributos criados pelo mestre para as fichas.
* `openrpg_fichas_<id>`: Registros preenchidos de fichas associadas à campanha.

---

[← Escopo e Requisitos](03-Escopo-e-Requisitos) | [Próximo: Módulos e Funcionalidades →](05-Modulos-e-Funcionalidades)
