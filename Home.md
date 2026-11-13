# 🎲 OpenRPG — Wiki do Projeto

> **Documentação Viva e Apresentação da P2 (Segunda Avaliação)**  
> **Disciplina:** Tópicos Especiais em Sistemas para Internet II (ITE-004)  
> **Instituição:** Faculdade de Tecnologia da Baixada Santista Rubens Lara (FATEC Rubens Lara)  
> **Repositório:** [fatecrl-ite004/OpenRPG](https://github.com/fatecrl-ite004/OpenRPG)

---

## 👥 Integrantes da Equipe

| Nome do Aluno | Função / Papel |
| :--- | :--- |
| **Leandro Andrade dos Santos** | Desenvolvedor Fullstack / Documentação e Arquitetura |
| **Ryan Xavier Paz Corrêa Amaral** | Desenvolvedor Fullstack / Design e Interface |

---

## 🧭 Sumário Executivo

O **OpenRPG** é uma aplicação web concebida para auxiliar Mestres de RPG de Mesa (*Tabletop Role-Playing Games — TTRPG*), tanto novatos quanto experientes, na preparação, condução e gerenciamento dinâmico de suas sessões de jogo.

A proposta central do projeto é eliminar a burocracia mecânica das partidas — como o controle manual de pontos de vida, ordenação manual de turnos de iniciativa, fichas de papel rasuradas e cálculo disperso de munição e dano — sem impor a sobrecarga cognitiva e a complexidade técnica encontradas em plataformas virtuais pesadas (como Roll20 ou Foundry VTT).

```
   ┌─────────────────────────────────────────────────────────────────────────┐
   │                                OpenRPG                                  │
   │             "Agilidade Narrativa sem Sobrecarga Operacional"            │
   └────────────────────────────────────┬────────────────────────────────────┘
                                        │
                 ┌──────────────────────┴──────────────────────┐
                 ▼                                             ▼
   [ 👑 Área do Mestre ]                         [ 🗡️ Área do Jogador ]
   - Gestão de Campanhas unificada               - Ficha individual standalone
   - Painel do Mestre (Jogadores, Notas & Dados) - Import / Export de ficha individual (.json)
   - Fichas com Parâmetros Customizáveis         - Controle de Vida, CA, Inic e Mochila
   - Simulação de Combate Tático                 - 100% isolado das campanhas do mestre
```

---

## 📚 Índice de Navegação da Apresentação P2

Nesta documentação wiki, todo o conteúdo da apresentação da **P1** foi estruturado em capítulos modulares e interligados:

1. **[🎯 1. Visão Geral e Problema](01-Visao-Geral-e-Problema)**  
   *Contextualização do domínio dos RPGs de mesa, as principais dores do mestre moderno e a solução proposta.*

2. **[👥 2. Público-Alvo e Análise Competitiva](02-Publico-Alvo-e-Diferenciais)**  
   *Mapeamento de personas, benchmarking frente a concorrentes (Roll20, Foundry, D&D Beyond, Notion) e diferenciais competitivos.*

3. **[📋 3. Escopo e Requisitos](03-Escopo-e-Requisitos)**  
   *Definição de escopo essencial (MVP P1), importante e futuro, além da matriz de Requisitos Funcionais e Não-Funcionais.*

4. **[🏗️ 4. Arquitetura e Tecnologias](04-Arquitetura-e-Tecnologias)**  
   *Stack adotada na P1 (HTML5, CSS3 Moderno, JavaScript ES6+), design system escuro e persistência cliente-side isolada por campanha via LocalStorage.*

5. **[⚙️ 5. Módulos e Funcionalidades](05-Modulos-e-Funcionalidades)**  
   *Demonstração técnica e visual dos módulos entregues: Vitrine de Entrada, Área do Jogador (Ficha Solo), Painel do Mestre com Campanhas Unificadas, Fichas Parametrizáveis e Simulação de Combate.*

6. **[🚀 6. Entregas da P2 e Próximos Passos](06-Roadmap-e-Proximos-Passos-P2)**  
   *Consolidação dos avanços entregues na P2 (Vitrine, Ficha do Jogador, Portabilidade JSON, Acessibilidade, Temas e Criador de Temas) e próximos passos (Sincronização em tempo real e Grid 2D).*

---

## 💡 Destaques das Entregas (P1 & P2)

* **Zero Instalação:** Funciona instantaneamente direto no navegador sem necessidade de plugins pesados ou configuração prévia de servidor.
* **Isolamento por Campanha:** Cada campanha mantém suas próprias fichas, notas, participantes e combate salvos separadamente no navegador.
* **Fichas Customizáveis:** Mecânica pioneira de parâmetros dinâmicos criados pelo próprio mestre para atender a qualquer sistema de regras (D&D 5e, Tormenta 20, Ordem Paranormal, Call of Cthulhu).
* **Interface Imersiva Dark Mode:** Projetada para baixa fadiga visual e uso fluido durante sessões noturnas de RPG.

* **Vitrine e Separação de Papéis (P2):** Ponto de entrada limpo e neutro que roteia diretamente entre a Área do Mestre e a Área do Jogador sem atrito.
* **Área do Jogador Standalone (P2):** O jogador gerencia e edita sua própria ficha com inventário/mochila e dados vitais de forma 100% isolada, sem carregar menus do mestre.
* **Portabilidade Total JSON (P2):** Exportação e importação tanto de campanhas inteiras quanto de fichas individuais avulsas.
* **Acessibilidade e Feedback Sensorial (P2):** Ajuste de escala de texto, fonte para dislexia (Lexend), alto contraste, redução de animações e narração por voz de rolagens de dados.
* **Suíte de Temas e Criador de Temas Customizados (P2):** 4 temas visuais integrados (Dark Obsidian, Pergaminho Fantasia, Cyberpunk Night e Grimdark Monocromo), criador dinâmico de temas com cores livres, suporte a imagem de fundo com overlay regulável, live preview e exportação/importação em JSON.
