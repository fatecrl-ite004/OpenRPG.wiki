# 📋 3. Escopo e Requisitos do Projeto

## 3.1 Classificação do Escopo (Evolução P1 & Entrega P2)

O escopo do projeto foi estruturado de forma incremental. Enquanto a **P1** consolidou o núcleo de combate e parametrização, a entrega da **P2** expandiu a arquitetura para suportar a **separação de papéis (Mestre vs Jogador)**, **portabilidade completa em JSON**, **inventário/mochila** e **acessibilidade universal**.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        CLASSIFICAÇÃO DO ESCOPO                         │
├─────────────────────────┬─────────────────────────┬────────────────────┤
│   ENTREGUE NA P1        │     ENTREGUE NA P2      │   BACKLOG FUTURO   │
├─────────────────────────┼─────────────────────────┼────────────────────┤
│ • Campanhas e Isolamento│ • Vitrine de Entrada    │ • Backend / Socket │
│ • Fila de Iniciativa    │ • Área do Jogador (Solo)│ • Mapas táticos 2D │
│ • HP, Dor e Munição     │ • Import / Export JSON  │ • Compêndio de SRD │
│ • Rolador Poliédrico    │ • Mochila / Inventário  │                    │
│ • Fichas Parametrizáveis│ • Acessibilidade & Voz  │                    │
│ • Bloco de Notas auto   │ • Campanhas no Painel   │                    │
│                         │ • Temas & Criador Temas │                    │
└─────────────────────────┴─────────────────────────┴────────────────────┘
```

---

## 3.2 Requisitos Funcionais (RF)

| Identificador | Nome do Requisito | Descrição | Status / Entrega |
| :--- | :--- | :--- | :--- |
| **RF-01** | Gerenciar Campanhas | O sistema permite criar, editar nome/cenário/descrição, alternar e excluir campanhas unificadas no Painel do Mestre. | Concluído (P1/P2) ✅ |
| **RF-02** | Isolamento por Campanha | As fichas, jogadores, combatentes e notas ficam estritamente associados à campanha ativa. | Concluído (P1) ✅ |
| **RF-03** | Cadastro de Combatentes | Registro de participantes no combate (nome, PV, iniciativa, dor e 3 armas). | Concluído (P1) ✅ |
| **RF-04** | Ordenação de Iniciativa | Ordenação automática dos combatentes da maior iniciativa para a menor (#1, #2...). | Concluído (P1) ✅ |
| **RF-05** | Controle de Vida e Status | Atualização de PV em tempo real, cálculo percentual com barra colorida e status `⚔️ Ativo` ou `💀 Caído`. | Concluído (P1) ✅ |
| **RF-06** | Gestão de Munição | Controle de munição atual, máxima e limite de cartucho/pente para até 3 armas por combatente. | Concluído (P1) ✅ |
| **RF-07** | Ações de Combate | Duplicação rápida de combatentes (lacaios/monstros) e remoção de baixas da lista. | Concluído (P1) ✅ |
| **RF-08** | Lista Rápida do Mestre | Cadastro rápido de jogadores da mesa vinculado às fichas da campanha. | Concluído (P1) ✅ |
| **RF-09** | Rolador Poliédrico | Rolagem instantânea de d4, d6, d8, d10, d12, d20 e d100 com atalhos numéricos (1 a 7). | Concluído (P1/P2) ✅ |
| **RF-10** | Bloco de Notas Contínuo | Área de texto livre para anotações do Mestre com salvamento automático a cada digitação (`oninput`). | Concluído (P1) ✅ |
| **RF-11** | Parâmetros de Ficha | O Mestre cria campos customizados do tipo "Texto" ou "Número" aplicáveis a todas as fichas da campanha. | Concluído (P1) ✅ |
| **RF-12** | Editor de Fichas | Edição detalhada de vida máxima (HP), iniciativa, defesa (CA) e atributos dinâmicos. | Concluído (P1/P2) ✅ |
| **RF-13** | Vitrine de Entrada Neutra | Página inicial (`index.html`) desacoplada com roteamento claro entre perfil Mestre e Jogador. | Concluído (P2) ✅ |
| **RF-14** | Área do Jogador Standalone | Página exclusiva (`jogador.html`) sem menus do mestre para controle de ficha solo, PV atual/máx e dados. | Concluído (P2) ✅ |
| **RF-15** | Mochila e Inventário | Campo estruturado de inventário em todas as fichas para registro de armas, armaduras e suprimentos. | Concluído (P2) ✅ |
| **RF-16** | Backup e Portabilidade JSON | Exportação e importação de backup geral da campanha e de fichas individuais em formato `.json`. | Concluído (P2) ✅ |
| **RF-17** | Acessibilidade e Feedback Sensorial | Modal de configurações com escala de texto, alto contraste, fonte Lexend (dislexia) e áudio/fala para dados. | Concluído (P2) ✅ |
| **RF-18** | Temas e Criador de Temas Customizados | Alternância imediata entre 4 temas integrados (Dark Obsidian, Pergaminho, Cyberpunk, Grimdark) e Criador de Temas interativo com paleta de cores livre, suporte a imagem de fundo (arquivo local ou URL) com opacidade ajustável (0-100%), live preview e exportação/importação em JSON. | Concluído (P2) ✅ |

---

## 3.3 Requisitos Não-Funcionais (RNF)

| Identificador | Requisito Não-Funcional | Descrição Técnica e Critério de Aceite |
| :--- | :--- | :--- |
| **RNF-01** | **Performance e Tempo de Resposta** | A aplicação carrega de forma instantânea (< 1s) e operações de renderização no DOM ocorrem em menos de 100ms. |
| **RNF-02** | **Zero Dependências Pesadas** | Código desenvolvido em Vanilla JavaScript (ES6+), HTML5 e CSS3 nativos, sem necessidade de build ou frameworks pesados. |
| **RNF-03** | **Persistência Confiável Client-Side** | Armazenamento local via `window.localStorage` serializado em JSON com partições dedicadas para Mestre e Jogador. |
| **RNF-04** | **Usabilidade e Ergonomia Visual** | Interface com Design System flexível e suporte a múltiplos temas (Dark Obsidian, Pergaminho, Cyberpunk, Grimdark e Tema Customizado com imagem de fundo), contraste equilibrado e baixa fadiga ocular. |
| **RNF-05** | **Isolamento de Contexto de Uso** | A tela do jogador e a vitrine não expõem ferramentas de campanha ou controle de mestre, garantindo foco funcional. |
| **RNF-06** | **Compatibilidade Multiplataforma** | Compatível com todos os navegadores modernos (Google Chrome, Firefox, Edge, Safari e browsers mobile). |

---

[← Público-Alvo e Diferenciais](02-Publico-Alvo-e-Diferenciais) | [Próximo: Arquitetura e Tecnologias →](04-Arquitetura-e-Tecnologias)
