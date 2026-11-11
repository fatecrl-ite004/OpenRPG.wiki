# ⚙️ 5. Módulos e Funcionalidades Desenvolvidas

A entrega da **P2** do **OpenRPG** expandiu a plataforma para uma suíte completa composta por 5 módulos especializados:

---

## 5.1 Módulo 1: Vitrine de Entrada e Roteamento (`index.html`)

A porta de entrada do OpenRPG foi reprojetada para atuar como uma **vitrine neutra e imersiva**, sem menus laterais ou poluição de dados de campanha:
* **Entrada por Papel:** Escolha direta entre **"👑 Entrar como Mestre"** (direciona para `mestre.html`) e **"🗡️ Entrar como Jogador"** (direciona para `jogador.html`).
* **Apresentação de Recursos:** Destaques visuais das capacidades da plataforma (combate ágil, fichas universais, funcionamento 100% offline e sem login).
* **Configurações Rápidas:** Acesso ao modal de acessibilidade e preferências visuais direto no topo.

---

## 5.2 Módulo 2: Área do Jogador Standalone (`jogador.html`)

Módulo exclusivo desenvolvido na P2 para jogadores gerenciarem suas fichas de forma autônoma:
* **Foco no Personagem:** Interface limpa sem opções de campanhas ou ferramentas de mestre, contendo botão direto de retorno à Home.
* **Estatísticas Vitais & Combate:** Controle de Vida Máxima (HP), Vida Atual (com botões de cálculo rápido `-5`, `-1`, `+1`, `+5`, `Max`), Defesa (CA) e Iniciativa.
* **Mochila e Inventário Integrado:** Registro completo de equipamentos, armas, consumíveis e moedas.
* **Atributos Modulares:** Configuração livre de atributos/perícias com suporte ao padrão D&D/d20 ou criação dinâmica de novos campos (ex.: Sanidade, Mana).
* **Portabilidade Direta:** Botões para **Salvar Ficha** localmente, **Exportar Ficha (.json)** e **Importar Ficha (.json)** com leitura automática de formato.

---

## 5.3 Módulo 3: Painel do Mestre com Campanhas Unificadas (`mestre.html`)

O cockpit do narrador centraliza o controle geral da mesa:
* **Gerenciamento de Campanhas Integrado:** Criação, edição, seleção ativa, exclusão em cascata e backup geral em JSON diretamente no topo do painel.
* **Cadastro Rápido de Jogadores:** Registro ágil de participantes vinculados à campanha ativa.
* **Bloco de Notas Contínuo (Auto-Save):** Área de anotações secretas persistida a cada digitação (`oninput`) de forma isolada por campanha.
* **Rolador Poliédrico:** Rolagem com gerador pseudoaleatório de d4 a d100, atalhos de teclado (1 a 7) e narração sonora opcional.

---

## 5.4 Módulo 4: Gerenciador de Fichas Parametrizáveis (`fichas.html`)

Motor de fichas flexível para qualquer sistema de RPG de mesa:
* **Criação Livre de Parâmetros da Campanha:** O mestre cria atributos globais (Texto ou Número) que se propagam para as fichas daquela campanha.
* **Preenchimento Individual de Fichas:** Editor completo de vida, iniciativa, defesa, parâmetros e mochila.
* **Exportação e Importação Individual (`EXPORTAR` / `IMPORTAR`):** Cada ficha pode ser exportada individualmente em arquivo `.json` ou importada diretamente para a lista da campanha ativa.
* **Envio Direto para Combate:** Botão `⚔️ Ao Combate` que injeta o personagem na simulação com HP, CA e iniciativa prontos.

---

## 5.5 Módulo 5: Simulação de Combate Tático (`combate.html`)

Gerenciador de encontros focado em ritmo ágil e baixa sobrecarga operacional:
* **Fila de Iniciativa Automática:** Ordenação instantânea dos combatentes da maior para a menor iniciativa.
* **Controle de Rodadas e Turnos:** Rastreamento do combatente ativo na rodada com atalhos de teclado (Espaço / Setas).
* **Barras de Vida e Status:** Cálculo reativo com faixas visuais de integridade e indicador de baixa (`💀 Caído`).
* **Munição e Armas:** Monitoramento de cartuchos e recargas para até 3 armas por participante.

---

[← Arquitetura e Tecnologias](04-Arquitetura-e-Tecnologias) | [Próximo: Entregas da P2 e Próximos Passos →](06-Roadmap-e-Proximos-Passos-P2)
