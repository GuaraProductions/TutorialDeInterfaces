# Tutoriais de Interfaces na Godot

> Coleção de mini-projetos práticos para aprender a criar, estilizar, organizar e animar **interfaces gráficas (UI)** na **Godot Engine**.

**Versão do Godot:** Godot 4.8 (`Mobile`)

![Transição animada entre telas com Tween](docs/media/transicao.gif)

## Capturas de tela

| Menu Principal customizado | Tela de Opções |
|---|---|
| ![Menu Principal](docs/media/menu.png) | ![Tela de Opções](docs/media/tela-opcoes.png) |

## Módulos inclusos

Cada pasta corresponde a um vídeo/etapa da série de interfaces:

- **[`Video-1-Basico/`](Video-1-Basico/):** primeiros passos com nós `Control`, botões customizados ([`MeuBotaoCustomizado.tscn`](Video-1-Basico/MeuBotaoCustomizado.tscn)) e estilização básica.
- **[`Video-2-Transicao/`](Video-2-Transicao/):** orquestração e transição entre telas ([`Orquestrador.tscn`](Video-2-Transicao/Orquestrador.tscn), [`MenuPrincipal.tscn`](Video-2-Transicao/MenuPrincipal.tscn), [`TelaDeOpcoes.tscn`](Video-2-Transicao/TelaDeOpcoes.tscn)).
- **[`Video-3-Containers/`](Video-3-Containers/):** layout responsivo com Containers ([`TesteContainers.tscn`](Video-3-Containers/TesteContainers.tscn)).
- **[`Video-4-Animacao-e-Transicao/`](Video-4-Animacao-e-Transicao/):** animações de interface com [`AnimationPlayer`](Video-4-Animacao-e-Transicao/AnimationPlayer/ComoFuncionaAnimacao.tscn), [`AnimationPlayerOrquestrador`](Video-4-Animacao-e-Transicao/AnimationPlayerOrquestrador/), [`TweenOrquestrador`](Video-4-Animacao-e-Transicao/TweenOrquestrador/Orquestrador.tscn), [`Creditos`](Video-4-Animacao-e-Transicao/Creditos/Creditos.tscn) e [`CustomBlend`](Video-4-Animacao-e-Transicao/CustomBlend/CustomBlend.tscn).
- **[`Video-5-TelaDeOpcoes/`](Video-5-TelaDeOpcoes/):** estrutura de abas e opções ([`Opcoes.tscn`](Video-5-TelaDeOpcoes/Opcoes.tscn)).
- **[`Video-6-Ingame/`](Video-6-Ingame/):** exemplo de cena jogável para HUD in-game ([`Fase1.tscn`](Video-6-Ingame/Fase1.tscn) · [`Player.gd`](Video-6-Ingame/Player.gd)).

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuaraProductions/TutorialDeInterfaces.git
   ```
2. Abra o **Godot 4.8**, clique em **Importar** e selecione o arquivo [`project.godot`](project.godot).
3. Abra qualquer cena das pastas `Video-*` acima (por exemplo, [`Video-2-Transicao/Orquestrador.tscn`](Video-2-Transicao/Orquestrador.tscn)) e pressione `F6` para executar.
