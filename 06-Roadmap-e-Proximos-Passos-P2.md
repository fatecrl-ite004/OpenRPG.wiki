# 🚀 6. Roadmap e Próximos Passos (P2)

## 6.1 Retrospectiva da P1: O que foi alcançado

A primeira fase de desenvolvimento (**P1**) consolidou o núcleo funcional e a identidade do **OpenRPG**:

```
[ Planejado no README Original ] ────► [ Entregue com Êxito na P1 ]
  • Cadastro de campanhas/sessões         ✅ Hub multi-campanhas com isolamento total
  • Painel de combatentes e vida          ✅ Fila dinâmica de iniciativa, HP e munição
  • Rolador poliédrico                    ✅ Rolador rápido de d4 a d100
  • Fichas de personagem                  ✅ Fichas com parâmetros dinâmicos customizáveis
  • Anotações de campanha                 ✅ Bloco de notas com auto-save no painel
```

### Principais Aprendizados Técnicos:
1. **Poder do Vanilla JavaScript:** A ausência de dependências externas complexas proporcionou uma velocidade de resposta imediata na manipulação do DOM e simplificou drasticamente a manutenção do código.
2. **Eficácia do Isolamento por ID no Storage:** A convenção de chaveamento por campanha no LocalStorage preveniu conflitos de estado e viabilizou testes rápidos com múltiplos cenários.
3. **Validação da Usabilidade:** O design escuro com alto contraste e badges de status coloridos mostrou-se ergonômico e intuitivo para sessões noturnas.

---

## 6.2 Backlog Priorizado para a Segunda Avaliação (P2)

Para a segunda etapa do projeto (**P2**), o foco estratégico será a **portabilidade dos dados**, **sincronização multiusuário** e o **aprofundamento das regras de jogo**.

```mermaid
gantt
    title Planejamento de Desenvolvimento para a P2
    dateFormat  YYYY-MM-DD
    section Portabilidade
    Exportação/Importação JSON       :a1, 2026-10-26, 12d
    section Sistema de Itens
    Módulo de Inventário e Carga     :a2, 2026-11-08, 14d
    section Dados & Log
    Histórico de Rolagens Auditável :a3, 2026-11-20, 10d
    section Conectividade
    Estudo de Backend / WebSocket   :a4, 2026-11-28, 16d
    section Validação Final
    Testes de Usabilidade e Apresentação P2 :a5, 2026-12-12, 8d
```

### Detalhamento das Metas da P2:

1. **Exportação e Importação Portátil de Campanhas (JSON):**
   * Permitir que o Mestre baixe um arquivo `.json` com o estado completo de sua campanha (fichas, combates, jogadores e notas).
   * Possibilitar a importação direta desse arquivo em qualquer outro computador ou navegador sem perder dados.

2. **Módulo de Inventário e Equipamentos:**
   * Gestão detalhada de itens carregados por cada personagem.
   * Cálculo automático de peso total versus capacidade de carga máxima.

3. **Histórico e Log de Rolagem de Dados:**
   * Painel de auditoria das rolagens com registro de data/hora, tipo de dado utilizado e resultado obtido.

4. **Sincronização em Tempo Real (Multiplayer):**
   * Evolução da camada de persistência para uma API backend com WebSockets, permitindo que alterações feitas pelo Mestre sejam refletidas instantaneamente nas telas dos jogadores em seus próprios celulares ou notebooks. 

5. **Refinamento de Usabilidade e Acessibilidade:**
   * Ajustes de microinterações, atalhos de teclado para rolagem rápida e opções de temas visuais (Fantasia Clássica, Cyberpunk e Terror).

---

## 6.3 Conclusão da Apresentação P1

O **OpenRPG** cumpriu com sucesso todos os objetivos propostos para a entrega da P1. A plataforma entrega uma solução enxuta, confiável e altamente funcional para a comunidade de RPG de mesa, combinando simplicidade de uso com recursos avançados de combate e parametrização de fichas.

A base de código estabelecida serve como alicerce sólido para a expansão multiusuário e novos recursos previstos para a entrega final da disciplina.

---

[← Módulos e Funcionalidades](05-Modulos-e-Funcionalidades) | [Voltar ao Início da Wiki 🏠](Home)
