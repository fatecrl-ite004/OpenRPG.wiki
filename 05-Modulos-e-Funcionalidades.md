# ⚙️ 5. Módulos e Funcionalidades Desenvolvidas

A entrega da **P1** do **OpenRPG** é composta por quatro módulos interdependentes, projetados para cobrir o ciclo completo de preparação e condução de uma sessão de RPG de mesa.

---

## 5.1 Módulo 1: Hub de Campanhas (`index.html`)

O Hub de Campanhas é o ponto de entrada da aplicação e atua como o orquestrador do isolamento de dados.

```
+-----------------------------------------------------------------+
|  [◀] OpenRPG         [ 🏠 Início ] [ ⚔️ Combate ] [ 👑 Mestre ]  |
+-----------------------------------------------------------------+
|                                                                 |
|   🎲 CAMPANHA ATIVA: A Mina Perdida (Cenário: Fantasia Medieval)|
|   [ ⚔️ Ir para Combate ]        [ 👑 Ir para Painel do Mestre ]   |
|                                                                 |
|   📚 TODAS AS CAMPANHAS               [ + Nova Campanha ]       |
|   • A Mina Perdida (Ativa)                  [✏️ Editar]         |
|   • Neon Syndicate (Cyberpunk)              [Trocar] [✕]        |
|   • O Chamado das Sombras (Terror)          [Trocar] [✕]        |
+-----------------------------------------------------------------+
```

### Funcionalidades do Módulo:
* **Criação e Configuração de Campanhas:** O usuário define o nome da mesa, cenário/ambientação temática e uma sinopse narrativa.
* **Chaveamento Ativo:** Ao selecionar uma campanha diferente, a aplicação redireciona automaticamente o ponteiro do LocalStorage, garantindo que combates, anotações e fichas não se misturem.
* **Exclusão com Limpeza em Cascata:** Ao excluir uma campanha, o sistema limpa com segurança todas as chaves associadas àquele ID (`openrpg_personagens_<id>`, `openrpg_jogadores_<id>`, etc.).
* **Sidebar Persistente:** O menu lateral expansível preserva seu estado (aberto ou recolhido) entre recargas de tela.

---

## 5.2 Módulo 2: Controle de Sessão e Combate (`combate.html`)

Desenvolvido para eliminar o estresse dos encontros táticos e garantir um ritmo acelerado durante os combates.

```mermaid
flowchart TD
    A["Cadastrar Combatente (Nome, HP, Inic, Dor, Armas)"] --> B["Inserção no Array de Combatentes"]
    B --> C["Ordenação Automática: .sort(Iniciativa Decrescente)"]
    C --> D["Renderização dos Cards com Rank (#1, #2...)"]
    D --> E{"Alteração de Vida no Card"}
    E -- "Vida > 0" --> F["Status: ⚔️ Ativo | Barra Verde/Amarela"]
    E -- "Vida <= 0" --> G["Status: 💀 Caído | Estilo .is-defeated"]
```

### Recursos de Destaque:
* **Fila de Iniciativa Inteligente:** Os participantes são ordenados automaticamente em tempo real do maior para o menor valor de iniciativa, exibindo um distintivo de posição (`#1`, `#2`, `#3`).
* **Barra de Vida Dinâmica:** A barra de integridade reage instantaneamente aos pontos de vida inseridos, alternando entre três faixas visuais (`health-high` > 50%, `health-mid` 20% a 50%, e `health-low` < 20%).
* **Indicador de Baixa (`💀 Caído`):** Combatentes com 0 ou menos pontos de vida recebem opacidade reduzida e destaque visual vermelho, indicando inconsciência ou morte.
* **Acompanhamento de Munição:** Três slots dedicados com campos para munição atual, capacidade total e limite por pente/carregador.
* **Duplicação Rápida:** Botão de clone que permite duplicar criaturas instantaneamente (ex.: "Lobo 1", "Lobo 1 (Cópia)"), economizando tempo no preparo de encontros com múltiplos inimigos.

---

## 5.3 Módulo 3: Painel do Mestre (`mestre.html`)

O cockpit do Mestre para consulta rápida e gerenciamento da mesa sem sair da tela.

### Divisão em Dois Painéis:
1. **Cadastro Rápido de Jogadores da Campanha:**
   * Lista enxuta contendo nome do jogador, classe/ocupação e vida máxima.
   * Permite ao mestre saber em um vislumbre quais são os personagens oficiais integrantes da mesa.
2. **Caixa de Ferramentas do Narrador:**
   * **Rolador Poliédrico Integrado:** Botões dedicados para os dados clássicos de RPG: `d4`, `d6`, `d8`, `d10`, `d12`, `d20` e `d100`. Os resultados são gerados instantaneamente com indicação em destaque visual.
   * **Bloco de Notas Contínuo (Auto-Save):** Área de rascunho de texto livre com salvamento automático a cada digitação através do evento `oninput`. Informações sobre segredos da trama, pistas encontradas e nomes improvisados de NPCs nunca são perdidas.

---

## 5.4 Módulo 4: Gerenciador de Fichas Parametrizáveis (`fichas.html`)

Uma das inovações centrais do OpenRPG é a independência de regras fixas através de um construtor dinâmico de atributos.

```mermaid
sequenceDiagram
    autonumber
    actor Mestre as Mestre (DM)
    participant Modulo as Módulo de Fichas
    actor Jogador as Jogador / Ficha
    
    Mestre->>Modulo: Cria Parâmetro ("Força", tipo: Número)
    Mestre->>Modulo: Cria Parâmetro ("Histórico", tipo: Texto)
    Modulo-->>Modulo: Salva schema na campanha ativa
    Jogador->>Modulo: Cadastra nova ficha vinculada ao Jogador
    Modulo->>Jogador: Gera formulário dinâmico com os parâmetros criados
    Jogador->>Modulo: Preenche valores e clica em Salvar Alterações
    Modulo-->>Modulo: Persiste dados no LocalStorage
```

### Funcionalidades do Módulo:
* **Criação Livre de Parâmetros:** O mestre cria os campos que seu sistema exigir (ex.: Força, Destreza, Sanidade, Pontos de Mana, Defesa).
* **Tipagem Flexível:** Suporte a dados numéricos ou textuais, renderizando automaticamente inputs adaptados no formulário.
* **Vinculação de Personagem:** As fichas são indexadas ao nome do jogador e salvas dentro da campanha em uso.
* **Editor Interativo:** Permite carregar qualquer ficha existente para edição rápida dos atributos em tempo real.

---

[← Arquitetura e Tecnologias](04-Arquitetura-e-Tecnologias) | [Próximo: Roadmap e Próximos Passos (P2) →](06-Roadmap-e-Proximos-Passos-P2)
