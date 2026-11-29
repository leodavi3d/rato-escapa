# Rato Escapa

![Godot](https://img.shields.io/badge/Godot-v4.7.1.stable.official%20%5Ba13da4feb%5D-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-2D-555555)
![Plataformas](https://img.shields.io/badge/Plataformas-Web%20%7C%20Windows-0078D4)
![Projeto](https://img.shields.io/badge/Projeto-Acad%C3%AAmico-555555)

Jogo de puzzle e fuga baseado em grade (*grid-based*), desenvolvido em Godot e GDScript durante o Curso Superior de Tecnologia em Jogos Digitais do Instituto Federal do Rio de Janeiro (IFRJ).

**[Jogar online](https://leodavi3d.github.io/rato-escapa/)** · **[Baixar para Windows](https://github.com/leodavi3d/rato-escapa/releases/download/v1.1/RatoEscapa-v1.1.0-Windows.zip)** · **[Portfólio](https://leodavi3d.github.io/)**

## Sobre o jogo

Controle um rato preso em um calabouço, colete os quatro queijos e alcance a porta de saída antes de ser capturado pelo gato. Cada movimento corresponde a um passo na grade. Planeje o percurso, contorne os obstáculos e observe a rota de patrulha do inimigo.

### Características

- Movimentação em quatro direções, casa por casa.
- Quatro queijos para desbloquear a porta de saída.
- Gato com patrulhamento automático por coordenadas.
- Personagem com ciclo de caminhada de oito quadros e gráficos pré-renderizados.
- Tela de abertura, indicação PRESS START piscante e transição para a fase.
- Música, efeitos sonoros, telas de vitória e Game Over.
- Tela de apresentação do projeto após a vitória.

## Gameplay

<!-- Quando gravar o GIF, salve em docs/gameplay.gif e descomente a linha seguinte. -->
<!-- ![Gameplay de Rato Escapa](docs/gameplay.gif) -->

[Experimente a versão jogável no navegador.](https://leodavi3d.github.io/rato-escapa/)

## Controles

| Tecla | Ação |
| :---: | --- |
| ↑ | Mover para cima |
| ↓ | Mover para baixo |
| ← | Mover para a esquerda |
| → | Mover para a direita |
| Enter | Iniciar a partida ou retornar ao menu na tela de vitória |

Pressione as setas uma vez por movimento. Após o Game Over, o jogo retorna automaticamente ao menu inicial.

## Arquitetura e desenvolvimento

O bloqueio de movimento é implementado por uma matriz de coordenadas em GDScript, em vez de depender exclusivamente da física de colisão da engine.

- **Grid mapping:** obstáculos e limites são verificados por meio de coordenadas lógicas e de `Array[Vector2]`.
- **Separação lógico-visual:** passos lógicos de 25 unidades no eixo X e 50 no eixo Y são convertidos em passos visuais de 50 pixels.
- **Patrulhamento:** o gato percorre uma lista de posições em ida e volta, controlada por um temporizador.
- **Interações:** sinais de `Area2D` detectam coleta de queijo, contato com o inimigo e chegada à saída.
- **Estados e cenas:** abertura, apresentação da fase, gameplay, derrota e vitória possuem cenas próprias.

## Download e execução

### Web

Acesse [Rato Escapa no navegador](https://leodavi3d.github.io/rato-escapa/). Não é necessário instalar a Godot.

### Windows

Baixe [RatoEscapa-v1.1.0-Windows.zip](https://github.com/leodavi3d/rato-escapa/releases/download/v1.1/RatoEscapa-v1.1.0-Windows.zip), extraia o conteúdo e execute o jogo. Veja também as [releases](https://github.com/leodavi3d/rato-escapa/releases).

### Código-fonte

1. Clone o repositório:

   ```bash
   git clone https://github.com/leodavi3d/rato-escapa.git
   ```

2. Utilize o Godot `v4.7.1.stable.official [a13da4feb]`, a build de desenvolvimento informada pelo autor, e abra o arquivo `project.godot` no Project Manager. O campo `config/features` declara a família de compatibilidade `4.7`.
3. Aguarde a importação dos recursos e pressione `F5`.

A pasta `docs/` contém a exportação web. Para atualizar essa versão, utilize um preset de exportação Web compatível com o navegador e preserve os arquivos gerados pela engine.

## Estrutura do projeto

```text
rato-escapa/
├── assets/
│   ├── fonts/      # Fontes
│   ├── musics/     # Música e efeitos sonoros
│   └── sprites/    # Cenários, personagens, animações e interface
├── docs/           # Exportação web para o GitHub Pages
├── scenes/         # Cenas do jogo
├── scripts/        # Lógica em GDScript
├── project.godot   # Configuração do projeto
└── README.md       # Documentação
```

## Contexto acadêmico

Projeto inspirado no exercício de lógica de programação da página 23 do PDF da Aula 1 da disciplina **Programação de Jogos 2D**, ministrada pelo professor André Brazil. O exercício propõe declarar as coordenadas X e Y do rato para coletar os queijos e escapar do calabouço antes de ser capturado pelo gato.

- **Instituição:** IFRJ — Campus Engenheiro Paulo de Frontin
- **Curso:** Tecnologia em Jogos Digitais
- **Período:** 1º período — 2026.2
- **Tecnologias:** Godot `v4.7.1.stable.official [a13da4feb]`, GDScript, Adobe Photoshop, Git e GitHub

## Autor e créditos

**Léo Davi (Leonardo Davi Santos) — [@leodavi3d](https://github.com/leodavi3d)**  
Desenvolvimento e implementação do projeto acadêmico.

[Portfólio](https://leodavi3d.github.io/) · [ArtStation](https://www.artstation.com/leodavi3d) · [LinkedIn](https://www.linkedin.com/in/leodavi3d/)

A referência inicial de arte e design é o exercício didático da disciplina. O repositório contém músicas identificadas como Panda Beats e efeitos sonoros identificados pelos nomes de seus arquivos, incluindo Floraphonic, Koiroylers, Phatphrogstudio e PW23check. Os direitos sobre recursos de terceiros pertencem aos respectivos titulares. As fontes originais e as licenças de distribuição desses materiais devem ser confirmadas e complementadas com links e créditos específicos.

Projeto acadêmico e de portfólio, sem finalidade comercial. A disponibilização do código não concede direitos de uso ou redistribuição de recursos de terceiros.

Músicas:
Intro: Castle Dash - Panda Beats
Tema Fase 1-1: Press Play - Panda Beats
Sound Effects: Pixabay
