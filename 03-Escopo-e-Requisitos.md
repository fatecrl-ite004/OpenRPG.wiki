# 📋 3. Escopo e Requisitos do Projeto

## 3.1 Classificação do Escopo (Visão P1 vs Evolução)

O escopo do projeto foi priorizado para garantir a entrega de um **Produto Mínimo Viável (MVP)** robusto, estável e completamente funcional para a apresentação da **P1**, deixando melhorias incrementais estruturadas para as fases subsequentes.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        CLASSIFICAÇÃO DO ESCOPO                         │
├─────────────────────────┬─────────────────────────┬────────────────────┤
│   ESSENCIAL (MVP - P1)  │     IMPORTANTE (P2)     │   OPCIONAL (FUTURO)│
├─────────────────────────┼─────────────────────────┼────────────────────┤
│ • Hub de Campanhas      │ • Backend & Sincronia   │ • Mapas táticos 2D │
│ • Fila de Iniciativa    │ • Import / Export JSON  │ • Temas estéticos  │
│ • HP, Dor e Munição     │ • Inventário com peso   │ • Áudio ambiente   │
│ • Rolador Poliédrico    │ • Histórico de rolagens │ • Compêndio de SRD │
│ • Fichas Parametrizáveis│ • Autenticação de contas│                    │
│ • Bloco de Notas auto   │                         │                    │
└─────────────────────────┴─────────────────────────┴────────────────────┘
```

---

## 3.2 Requisitos Funcionais (RF)

| Identificador | Nome do Requisito | Descrição | Status na P1 |
| :--- | :--- | :--- | :--- |
| **RF-01** | Gerenciar Campanhas | O sistema deve permitir criar, editar nome/cenário/descrição, alternar e excluir campanhas. | Concluído ✅ |
| **RF-02** | Isolamento por Campanha | As fichas, jogadores, combatentes e notas devem ficar estritamente associados à campanha ativa. | Concluído ✅ |
| **RF-03** | Cadastro de Combatentes | O usuário deve poder registrar participantes no combate (nome, PV, iniciativa, dor e 3 armas). | Concluído ✅ |
| **RF-04** | Ordenação de Iniciativa | O sistema deve ordenar automaticamente os combatentes da maior iniciativa para a menor (#1, #2...). | Concluído ✅ |
| **RF-05** | Controle de Vida e Status | Atualização de PV em tempo real, cálculo percentual com barra colorida e status `⚔️ Ativo` ou `💀 Caído`. | Concluído ✅ |
| **RF-06** | Gestão de Munição | Controle de munição atual, máxima e limite de cartucho/pente para até 3 armas por combatente. | Concluído ✅ |
| **RF-07** | Ações de Combate | Possibilidade de duplicar combatentes existentes (monstros/lacaios) e remover baixas da lista. | Concluído ✅ |
| **RF-08** | Lista Rápida do Mestre | Cadastro rápido de jogadores da mesa (nome, classe e vida máxima) no Painel do Mestre. | Concluído ✅ |
| **RF-09** | Rolador Poliédrico | Rolagem instantânea com gerador pseudoaleatório de dados: d4, d6, d8, d10, d12, d20 e d100. | Concluído ✅ |
| **RF-10** | Bloco de Notas Contínuo | Área de texto livre para anotações do Mestre com salvamento automático a cada caractere digitado (`oninput`). | Concluído ✅ |
| **RF-11** | Parâmetros de Ficha | O Mestre pode criar campos customizados do tipo "Texto" ou "Número" aplicáveis a todas as fichas da campanha. | Concluído ✅ |
| **RF-12** | Editor de Fichas | Cadastro, visualização, edição dinâmica de campos e exclusão de fichas de personagens por jogador. | Concluído ✅ |

---

## 3.3 Requisitos Não-Funcionais (RNF)

| Identificador | Requisito Não-Funcional | Descrição Técnica e Critério de Aceite |
| :--- | :--- | :--- |
| **RNF-01** | **Performance e Tempo de Resposta** | A aplicação deve carregar de forma instantânea (< 1s) e operações de renderização no DOM devem ocorrer em menos de 100ms. |
| **RNF-02** | **Zero Dependências Pesadas** | Código desenvolvido em Vanilla JavaScript (ES6+), HTML5 e CSS3 nativos, sem necessidade de transpilação pesada ou frameworks de alto custo. |
| **RNF-03** | **Persistência Confiável Client-Side** | Todos os dados são armazenados localmente via `window.localStorage` no padrão JSON serializado, preservando o estado mesmo ao recarregar a página. |
| **RNF-04** | **Usabilidade e Ergonomia Visual** | Interface concebida sob paleta Dark Theme (#0f1117, #161922, #1a1e29) para mitigar a fadiga ocular em sessões prolongadas de jogo. |
| **RNF-05** | **Responsividade de Navegação** | Menu lateral (*Sidebar*) retrátil com persistência de estado (aberto/fechado) para otimizar espaço de tela em diferentes resoluções. |
| **RNF-06** | **Compatibilidade Multiplataforma** | Compatível com todos os navegadores modernos (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari e navegadores mobile). |

---

[← Público-Alvo e Diferenciais](02-Publico-Alvo-e-Diferenciais) | [Próximo: Arquitetura e Tecnologias →](04-Arquitetura-e-Tecnologias)
