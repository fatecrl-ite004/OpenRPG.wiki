# ⚙️ 5. Módulos e Funcionalidades Desenvolvidas

A entrega da **P2** do **OpenRPG** expandiu a plataforma para uma suíte completa composta por 6 módulos e subsistemas especializados:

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



## 5.6 Módulo Compartilhado: Sistema de Temas e Criador de Temas Customizados (`settings.js` & `style.css`)

Subterrâneo a todas as telas da plataforma, o motor de personalização visual oferece ambientação imersiva e autonomia estética total para narradores e jogadores:
* **Suíte de 4 Temas Pré-definidos:**
  * **Dark Obsidian (Padrão):** Visual escuro moderno, equilibrado e elegante, ideal para uso noturno sem cansaço visual.
  * **Pergaminho Fantasia:** Paleta sépia em tons terrosos, castanhos e âmbar, perfeita para ambientações medievais clássicas e fantasia de época.
  * **Cyberpunk Night:** Tons escuros com contrastes marcantes em azul profundo e ciano neon elétrico, desenhado para cenários futuristas, sci-fi e alta tecnologia.
  * **Grimdark Monocromo:** Estética minimalista monocromática em escala de cinzas e grafite com toques em vermelho carmesim, voltada para horror gótico, fantasia sombria e cenários de guerra brutal.
* **Criador de Temas Customizados Interativo:**
  * **Paleta de Cores Livre:** Controles tipo *color picker* para customização direta de Fundo da Aplicação (`--bg-app`), Fundo dos Painéis/Cards (`--bg-card`), Fundo da Barra Lateral (`--bg-sidebar`), Cor do Texto Principal (`--text-main`), Cor de Destaque (`--accent`) e Cor das Bordas (`--border-color`).
  * **Cálculo Automático de Harmonia e Contraste:** O motor calcula dinamicamente variantes de luminosidade e transparência (`--bg-card-hover`, `--bg-input`, `--text-muted`, `--accent-hover`, `--accent-subtle`, `--border-hover`) a partir das cores escolhidas.
  * **Imagem de Fundo Personalizada (Background Image):** Suporte nativo tanto a upload de arquivo de imagem local (convertido para DataURL no navegador) quanto inserção de link/URL externa.
  * **Controle de Opacidade do Overlay:** Slider interativo (0% a 100%) para escurecer a imagem de fundo com camada gradiente calculada sobre a cor do app, garantindo legibilidade absoluta do texto e cards sobre qualquer gravura.
  * **Live Preview em Tempo Real:** As alterações de cores e imagem são refletidas instantaneamente na interface enquanto o modal está aberto, com cancelamento inteligente (restaura exatamente o estado anterior caso o usuário cancele ou pressione Esc).
  * **Portabilidade em Arquivos JSON:** Botões dedicados de **Exportar Tema** (gera download do arquivo `tema_<slug>.json`) e **Importar Tema** (carrega arquivos JSON de temas criados ou compartilhados pela comunidade).
  * **Persistência Global Transversal:** O tema escolhido ou personalizado é sincronizado via `localStorage` e aplicado imediatamente a todos os módulos (`index.html`, `mestre.html`, `jogador.html`, `fichas.html` e `combate.html`).

---

[← Arquitetura e Tecnologias](04-Arquitetura-e-Tecnologias) | [Próximo: Entregas da P2 e Próximos Passos →](06-Roadmap-e-Proximos-Passos-P2)
