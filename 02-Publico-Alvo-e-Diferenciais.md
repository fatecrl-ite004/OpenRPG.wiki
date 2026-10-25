# 👥 2. Público-Alvo e Análise Competitiva

## 2.1 Público-Alvo e Personas

O **OpenRPG** foi desenhado com base nas necessidades reais da comunidade de jogos de interpretação (Geek / TTRPG), contemplando diferentes perfis de usuários:

### Persona 1: O Mestre de Mesa Pragmático (DM / GM)
* **Perfil:** Mestres experientes ou novatos que narram semanalmente mesas presenciais ou através de chamadas de voz (Discord/Google Meet).
* **Objetivo:** Controlar turnos, dados e fichas em um único monitor ou notebook sem perder o contato visual com os jogadores.
* **Dor:** Cansaço de lidar com ferramentas complexas (Roll20/Foundry) que exigem 10 horas de preparação prévia para 3 horas de jogo, ou fichas de papel com borracha desgastada.
* **Benefício com o OpenRPG:** Cadastra a campanha em 1 minuto, adiciona combatentes, define iniciativa em segundos e acompanha a integridade do grupo visualmente.

### Persona 2: O Jogador de RPG
* **Perfil:** Integrante de mesas que busca praticidade para consultar e atualizar os parâmetros de seu personagem.
* **Objetivo:** Manter seus pontos de vida, armas e atributos salvos sem medo de perder anotações ou rasurar a folha física.
* **Benefício com o OpenRPG:** Visualização limpa, moderna e responsiva da ficha digital personalizada conforme as regras da campanha ativa.

---

## 2.2 Benchmarking Competitivo

A tabela a seguir compara as principais soluções do mercado com o posicionamento adotado pelo **OpenRPG**:

| Critério de Comparação | Roll20 | Foundry VTT | D&D Beyond | Notion / Trello | **OpenRPG (P1)** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Curva de Aprendizado** | Alta (complexa) | Muito Alta | Média | Baixa | **Extremamente Baixa** |
| **Foco Principal** | Grid / Miniaturas | Automação pesada | Sistema D&D 5e | Notas Genéricas | **Agilidade Narrativa** |
| **Consumo de Hardware** | Médio a Alto | Alto (Node/WebGL) | Médio | Leve | **Ultra Leve (Vanilla)** |
| **Custo de Acesso** | Freemium (limitado) | Pago (Licença Única)| Pago por Livro | Gratuito | **100% Livre e Gratuito** |
| **Suporte a Múltiplos Sistemas**| Sim (com macros) | Sim (módulos) | Não (Apenas D&D) | Manual | **Sim (Parâmetros Livres)** |
| **Iniciativa e Combate Ágil** | Lento / Burocrático | Complexo | Integrado ao D&D | Não possui | **Instantâneo com 1 clique** |
| **Uso em Mesas Presenciais** | Desconfortável | Difícil | Médio | Regular | **Excelente (Painel Mestre)**|

---

## 2.3 Diferenciais Competitivos e Inovação

```mermaid
graph TD
    subgraph Diferenciais["Diferenciais do OpenRPG"]
        D1["⚡ Leveza & Agilidade Máxima"]
        D2["🧩 Parâmetros Customizáveis pelo Mestre"]
        D3["⚔️ Rastreador Integrado de Combate e Munição"]
        D4["📁 Isolamento Absoluto por Campanha"]
        D5["🎨 UI Dark Theme Imersiva"]
    end

    D1 --> R["🎯 Sessões Fluidas sem Pausas"]
    D2 --> R
    D3 --> R
    D4 --> R
    D5 --> R
```

1. **Simplicidade Operacional Sem Bloqueios:** Ao contrário de VTTs que exigem alinhar grids, carregar texturas de 50MB e configurar visões de luz para cada token, o OpenRPG foca nos dados vitais: *Quem age agora? Quanto de vida resta? Quantos tiros sobram no pente?*
2. **Sistema Agnóstico de Fichas (Parâmetros Dinâmicos):** Em vez de forçar o usuário a preencher campos engessados que só servem para um sistema específico, o Mestre define quais campos sua campanha precisa (ex.: *Sanidade* para Call of Cthulhu, *Ki* para Tormenta 20, *Créditos* para Cyberpunk).
3. **Munição e Condições em Combate:** O módulo de combate oferece acompanhamento dedicado de 3 slots de armas com munição atual, máxima e capacidade do pente, além de indicador dinâmico de abatido (`💀 Caído`) e barra de vida reativa.
4. **Zero Latência Local:** Como os dados residem com segurança no armazenamento local (`localStorage`) do navegador, as alterações não sofrem engasgos causados por instabilidades de conexão externa durante a rodada.

---

[← Visão Geral e Problema](01-Visao-Geral-e-Problema) | [Próximo: Escopo e Requisitos →](03-Escopo-e-Requisitos)
