# 🎲 OpenRPG — Wiki do Projeto

> **Documentação Viva e Apresentação da P1 (Primeira Avaliação)**  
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
   ┌─────────────────────────────────────────────────────────────┐
   │                          OpenRPG                            │
   │        "Agilidade Narrativa sem Sobrecarga Operacional"     │
   └───────┬─────────────────────┬─────────────────────┬─────────┘
           │                     │                     │
           ▼                     ▼                     ▼
   [ 🎲 Campanhas ]     [ ⚔️ Combate Ágil ]   [ 👑 Painel Mestre ]
   - Isolamento total   - Fila de iniciativa   - Rolador d4 a d100
   - Multi-cenários     - HP & Dor reativos    - Bloco de notas auto
   - Chaveamento fácil  - Gestão de munição    - Fichas modulares
```

---

## 📚 Índice de Navegação da Apresentação P1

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
   *Demonstração técnica e visual dos 4 módulos entregues: Hub de Campanhas, Controle de Sessão & Combate, Painel do Mestre e Fichas Parametrizáveis.*

6. **[🚀 6. Roadmap e Próximos Passos (P2)](06-Roadmap-e-Proximos-Passos-P2)**  
   *Retrospectiva dos resultados alcançados no MVP da P1, cronograma e backlog de evolução para a entrega da P2.*

---

## 💡 Destaques da Entrega P1

* **Zero Instalação:** Funciona instantaneamente direto no navegador sem necessidade de plugins pesados ou configuração prévia de servidor.
* **Isolamento por Campanha:** Cada campanha mantém suas próprias fichas, notas, participantes e combate salvos separadamente no navegador.
* **Fichas Customizáveis:** Mecânica pioneira de parâmetros dinâmicos criados pelo próprio mestre para atender a qualquer sistema de regras (D&D 5e, Tormenta 20, Ordem Paranormal, Call of Cthulhu).
* **Interface Imersiva Dark Mode:** Projetada para baixa fadiga visual e uso fluido durante sessões noturnas de RPG.
