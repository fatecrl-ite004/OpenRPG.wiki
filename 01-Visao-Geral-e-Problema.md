# 🎯 1. Visão Geral e Problema

## 1.1 Contexto e Domínio

O **RPG de Mesa** (*Tabletop Role-Playing Game — TTRPG*) é uma modalidade lúdica e colaborativa na qual um grupo de participantes cria e vivencia narrativas compartilhadas. Nesse ecossistema:
* O **Mestre** (*Dungeon Master / Game Master*) é o responsável por arbitrar regras, descrever cenários, interpretar personagens não jogáveis (NPCs) e orquestrar combates e desafios.
* Os **Jogadores** controlam seus respectivos personagens (PJs), reagindo às situações descritas e tomando decisões baseadas nos atributos e habilidades de suas fichas.

Embora o RPG seja tradicionalmente analógico (papel, lápis, dados e livros físicos), o avanço das comunicações digitais e as sessões híbridas/remotas aumentaram exponencialmente a demanda por soluções digitais que auxiliem na condução das partidas.

---

## 1.2 O Problema

Durante a realização de uma sessão de RPG, o Mestre precisa gerenciar simultaneamente dezenas de variáveis críticas sob pressão de tempo:

1. **Dispersão de Fichas e Registros Físicos:** Fichas de papel acumulam rasuras constantes em pontos de vida, munições e inventários, perdendo legibilidade com rapidez.
2. **Lentidão no Combate (Fricção Mecânica):** A cada encontro de combate, o mestre precisa anotar a iniciativa de todos os heróis e monstros, ordenar manualmente os turnos, acompanhar pontos de vida individuais, penalidades de dano/dor e contagem de projéteis.
3. **Sobrecarga Cognitiva do Mestre:** A necessidade de alternar entre múltiplos livros de regras, blocos de notas, fichas soltas e calculadoras interrompe o fluxo da fala e destrói o clima de imersão (*suspension of disbelief*).
4. **Ineficiência das Ferramentas Atuais:**
   * **Plataformas VTT Pesadas (Roll20, Foundry VTT):** Exigem horas de configuração de mapa, iluminação dinâmica, compra de livros digitais e consomem recursos excessivos de hardware e largura de banda, sendo muitas vezes frustrantes para mesas casuais ou narrativas.
   * **Ferramentas Genéricas (Notion, Trello, Google Docs):** Não possuem inteligência de RPG nativa (rolagem integrada de dados, ordenação automática de iniciativa, barras interativas de HP, controle de munição).

```
┌────────────────────────────────────────────────────────────────────────┐
│                          DORES NA MESA DE RPG                          │
├───────────────────────┬────────────────────────┬───────────────────────┤
│    Fichas Rasuradas   │   Lentidão no Combate  │  Complexidade VTT     │
│   e Papéis Dispersos  │  e Interrupção da Fala │   Curva de Aprendizado│
└───────────────────────┴────────────────────────┴───────────────────────┘
                                   │
                                   ▼
          Frustração do Mestre e Perda de Ritmo da Campanha
```

---

## 1.3 A Solução Proposta: OpenRPG

O **OpenRPG** surge como uma plataforma web centralizada, ágil e focada no essencial da experiência de mesa. A premissa central é entregar ao Mestre e aos Jogadores uma interface visual rápida, responsiva e autoexplicativa.

```mermaid
flowchart LR
    subgraph Entrada["Preparação & Gestão"]
        A["🎲 Criar Campanha"] --> B["📝 Cadastrar Fichas & Parâmetros"]
        A --> C["👥 Gerenciar Mesa de Jogadores"]
    end

    subgraph Sessao["Durante a Sessão ao Vivo"]
        D["⚔️ Ordem de Iniciativa Automática"]
        E["❤️ HP Dinâmico e Status Ativo/Caído"]
        F["🎯 Gestão de 3 Slots de Munição"]
        G["🎲 Rolador Poliédrico (d4 a d100)"]
        H["📋 Bloco de Notas com Auto-Save"]
    end

    Entrada --> Sessao
    Sessao --> I["✨ Sessão Fluida e Narrativa Imersiva"]
```

### Pilares Fundamentais do OpenRPG:
* **Foco no Ritmo Narrativo:** Operações críticas de combate (alterar vida, avançar turno, gastar tiro) são executadas com um clique ou alteração de número, sem janelas de confirmação desnecessárias.
* **Isolamento de Campanhas:** O Mestre pode alternar entre campanhas de fantasia medieval, cyberpunk ou terror contemporâneo com um clique, mantendo notas, personagens e combates estritamente separados.
* **Universalidade e Customização:** Não restringe o usuário a uma regra fixa: através do sistema de parâmetros da ficha, o Mestre decide os atributos aplicáveis à sua história.
* **Acesso Imediato:** Aplicação puramente web executável em qualquer navegador moderno sem necessidade de downloads de gigabytes ou assinaturas obrigatórias.

---

[← Voltar ao Início](Home) | [Próximo: Público-Alvo e Diferenciais →](02-Publico-Alvo-e-Diferenciais)
