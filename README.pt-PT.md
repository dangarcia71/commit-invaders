<p align="center">
  <img src="assets/cover.png" alt="Imagem promocional de Commit Invaders — 64K Edition" width="100%">
</p>

# Commit Invaders — 64K Edition

**You've spent all year making commits. Now destroy them!**

![Versão](https://img.shields.io/badge/version-1.0.0-238636) ![Edição](https://img.shields.io/badge/edition-64K-f2cc60) ![Dependências](https://img.shields.io/badge/dependencies-0-238636)

[English (UK)](README.md)

*Parece trabalho. Joga-se como um arcade.*

Commit Invaders é um jogo independente de tiro horizontal retro, inspirado no gráfico de contribuições do GitHub. Em vez de criar contribuições, a tua missão é destruí-las. Controla a nave à direita, dispara para a esquerda e limpa mapas gerados aleatoriamente, com dificuldade crescente.

**Um ficheiro. 64K. Zero dependências. Puro arcade.**

## Jogar

Abre `index.html` num navegador moderno. Não é necessária instalação, compilação, conta, chave de API ou ligação à Internet para jogar localmente. Prime Espaço ou clica no jogo para começar. Se o teclado não responder, clica primeiro na área de jogo.

## Controlos

| Controlo | Ação |
| --- | --- |
| Cima / Baixo ou W / S | Mover a nave |
| Espaço | Iniciar / disparar |
| A | Ativar ou desativar disparo automático |
| P | Pausar / retomar |
| M | Ativar ou desativar som |
| Rato / toque | Manter pressionado e mover verticalmente para controlar a nave e disparar |

Ao registar um recorde, utiliza Cima/Baixo (ou W/S) para escolher um carácter, Espaço/Enter/Direita para confirmar e Esquerda/Backspace para recuar. Em ecrãs táteis, toca na zona superior ou inferior para alternar caracteres e na zona central para confirmar.

## Jogabilidade

- Mapas procedimentais de 53 × 7 células; não são recolhidos dados reais de contas GitHub.
- Os blocos mais luminosos exigem mais disparos. Destrói todos os blocos destrutíveis para avançar.
- Começa com três vidas. Recolhe power-ups e evita os obstáculos.
- Limpa um nível antes de qualquer bloco sobrevivente completar uma volta ao mapa para receber um **Perfect Bonus** de 500 × nível; o bónus normal é de 250 × nível.
- As paletas cromáticas alternam a cada cinco níveis; a densidade dos mapas e a velocidade aumentam dentro de limites definidos.
- Modo de demonstração automático, efeitos sonoros chiptune sintetizados e tabela local dos três melhores recordes, com iniciais de três caracteres.

### Progressão dos níveis

| Nível | Nova mecânica |
| ---: | --- |
| 1 | Blocos de contribuições |
| 2 | Escudo de três camadas |
| 3 | Vida extra |
| 4 | Planetas indestrutíveis |
| 5 | Minas: cinco disparos, explosão em área |
| 6 | Inimigos em corredores livres |
| 7 | Disparo triplo |
| 8 | Câmara lenta |
| 9 | Bomba de ecrã |
| 10 | Disparos inimigos |

O desafio continua para além do nível 10.

## O desafio dos 64K

Inspirado nas limitações dos primeiros computadores pessoais e máquinas arcade, o jogo completo cabe em **65 536 bytes (64 KiB)**, incluindo o favicon e a fonte Press Start 2P incorporados. O limite aplica-se ao HTML autónomo, não às imagens promocionais nem à documentação do repositório.

A edição de distribuição não inclui comentários no código; a edição de desenvolvimento mantém-nos para facilitar a leitura. Ambas foram concebidas para respeitar o mesmo limite. Não são necessárias frameworks ou bibliotecas externas em tempo de execução.

## Arquitetura técnica

| Componente | Tecnologia |
| --- | --- |
| Renderização | HTML5 Canvas 2D e sprites pixelizados |
| Lógica | JavaScript puro; passo fixo de simulação a 60 Hz |
| Animação | requestAnimationFrame |
| Áudio | Web Audio API; efeitos sonoros gerados por código |
| Armazenamento | localStorage; recordes locais |
| Recursos | ICO e fonte WOFF2 incorporados |

Os recordes são locais ao navegador e podem perder-se ao limpar os seus dados. A persistência em ficheiros abertos localmente depende do comportamento do navegador. Não existe classificação global, telemetria nem validação de pontuações no servidor.

### Depuração

O jogo expõe intencionalmente `window.__g` para depuração local e testes através de scripts. Não constitui uma API pública estável. O estado do jogo e os recordes locais não foram concebidos para resistir a manipulação.

## Estrutura do repositório

```text
commit-invaders/
├── index.html                 # Edição de distribuição autónoma
├── src/
│   └── commit-invaders.html   # Edição de desenvolvimento comentada
├── assets/
│   └── cover.png              # Imagem promocional
├── licenses/
│   └── OFL-PressStart2P.txt   # Licença da fonte
├── README.md
├── README.pt-PT.md
├── CHANGELOG.md
└── LICENSE
```

## Born from nostalgia. Built with modern code.

Commit Invaders é uma homenagem à época dourada das máquinas arcade: regras simples, resposta imediata, dificuldade crescente e a irresistível vontade de jogar só mais uma vez. Transporta esse espírito para o quotidiano do desenvolvimento de software.

## Créditos e licenciamento

Criado por **Daniel Garcia / DG LABS** em 2026.

[Website](https://danielgarcia.pt) · [DG LABS](https://labs.danielgarcia.pt) · [GitHub](https://github.com/dangarcia71)

Copyright © 2026 Daniel Garcia. Consulta `LICENSE` para os termos de licenciamento do projeto após publicação. A fonte Press Start 2P está licenciada separadamente sob a SIL Open Font License 1.1; o respetivo aviso de direitos de autor e licença acompanham a distribuição em `licenses/OFL-PressStart2P.txt`.

Projeto independente, sem afiliação ou aprovação oficial do GitHub.
