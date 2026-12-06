# SuperMauricio

> aventura cômica de plataforma com mundos, segredos e pontuação, criada por [Gabriel Lúcio de Araújo](https://github.com/gabrielaraujo-eng).

![Top Language](https://img.shields.io/github/languages/top/gabrielaraujo-eng/super-mauricio)
![Languages Count](https://img.shields.io/github/languages/count/gabrielaraujo-eng/super-mauricio)
![Code Size](https://img.shields.io/github/languages/code-size/gabrielaraujo-eng/super-mauricio)
![Repository Size](https://img.shields.io/github/repo-size/gabrielaraujo-eng/super-mauricio)
![Link Checker](https://github.com/gabrielaraujo-eng/super-mauricio/actions/workflows/link-checker.yml/badge.svg)
![Deploy Status](https://github.com/gabrielaraujo-eng/super-mauricio/actions/workflows/pages.yml/badge.svg)

<p align="center">
  <a href="https://gabrielaraujo-eng.github.io/super-mauricio/">
    <img src="./assets/super-mauricio-banner.png" alt="Banner de SuperMauricio" width="100%" />
  </a>
</p>

<p align="center"><strong><a href="https://gabrielaraujo-eng.github.io/super-mauricio/">▶ Jogar SuperMauricio</a></strong></p>

**SuperMauricio** é uma aventura de plataforma com mundos, inimigos, segredos, conquistas, cofre secreto e um Mundo Invertido. Explore as fases, pise nos inimigos e recupere os remédios do Dr. Receitus.

## Jogar

- **[Abrir a versão publicada](<https://gabrielaraujo-eng.github.io/super-mauricio/>)**
- **[Ver o código no GitHub](https://github.com/gabrielaraujo-eng/super-mauricio)**
- **[Abrir o Arcade Gabriel](https://gabriel-lucio-arcade-c27ec.web.app/)**

A versão atual identificada neste repositório é **2.9** e permanece na raiz do projeto.

## O que foi melhorado nesta separação

Esta versão foi organizada como um projeto independente a partir do jogo publicado, mantendo a versão atual na raiz e o histórico em pastas próprias. Além da documentação própria, foram ajustados:

- título, descrição, autoria e URL canônica para o novo repositório;
- metadados de tema e compartilhamento para navegadores e redes sociais;
- documentação de controles, compatibilidade e arquitetura;
- workflow preparado para publicação no GitHub Pages;
- banner e favicon próprios do jogo;
- remoção dos arquivos de coleta de dados e dos backups técnicos.

**SuperMauricio** preserva as funcionalidades centrais do jogo: O jogo preserva mundos e fases, pontuação, conquistas, inimigos, segredos, cofre, senha do botão secreto, Dr. Receitus e Mundo Invertido.

## Controles

| Ação | Teclado e mouse | Touch |
| --- | --- | --- |
| Andar | setas ou `A`/`D` | controles na tela quando disponíveis |
| Pular | tecla indicada na interface | botão de pulo |
| Agachar | seta para baixo ou `C` | botão de agachar |
| Navegar nos menus | setas e `Enter` | tocar nos botões |
| Abrir controles | botão **Controles** | botão na interface |
| Mundo Invertido | botão do menu após desbloquear | botão na interface |

Pise nos inimigos, explore os tijolos que brilham e descubra os números da senha do botão secreto. O objetivo principal é derrotar o Dr. Receitus no Mundo 5.

## Stack

- HTML, CSS e JavaScript client-side; física, fases, menus e pontuação executadas no navegador; recursos locais do projeto.
- Interface, regras e fluxo principal executados no cliente;
- workflow do GitHub Actions preparado para o GitHub Pages.

Não há backend próprio neste repositório.

## Estrutura

```text
.
├── index.html                 # versão atual do jogo
├── assets/                    # banner e favicon do projeto
├── versoes-antigas/           # versões históricas preservadas
├── README.md                  # documentação do projeto
└── .github/workflows/pages.yml # publicação no GitHub Pages
```

## Privacidade e dados locais

O jogo não envia pontuação, progresso ou dados pessoais para serviços externos. Qualquer estado local permanece no navegador. O repositório não contém o bloco de coleta de atividade, ranking ou envio de estatísticas que existia em versões anteriores.

## Roadmap

- separar CSS e JavaScript em módulos menores sem alterar a experiência atual;
- adicionar testes de fumaça para a abertura e o fluxo principal;
- revisar o carregamento das dependências CDN e oferecer uma estratégia offline;
- melhorar acessibilidade de menus, diálogos e indicadores da interface;
- adicionar uma página de changelog para as próximas versões.

## Jogos relacionados

- [Aethra Online](https://github.com/gabrielaraujo-eng/aethra-online)
- [Bastião 3D](https://github.com/gabrielaraujo-eng/bastiao-3d)
- [Clicker](https://github.com/gabrielaraujo-eng/clicker)
- [Xadrez](https://github.com/gabrielaraujo-eng/xadrez)
- [Cassino Pixel](https://github.com/gabrielaraujo-eng/cassino-pixel)
- [5h no Banheiro](https://github.com/gabrielaraujo-eng/5h-no-banheiro)

## Créditos

Criado por **Gabriel Lúcio de Araújo**. Com colaboração de **Jaco**. A versão publicada neste repositório é a referência atual desta separação. Os créditos e links do autor também estão disponíveis dentro do jogo quando aplicável.

## Histórico de versões

As versões antigas preservadas foram organizadas em [`versoes-antigas/`](./versoes-antigas/), cada uma em sua própria pasta. A versão atual permanece na raiz e continua sendo a referência publicada.

- `mauricio1.0`
- `mauricio2.0`
- `mauricio2.1`
- `mauricio2.2`
- `mauricio2.2.1`
- `mauricio2.3`
- `mauricio2.4`
- `mauricio2.5`
- `mauricio2.6`
- `mauricio2.7`
- `mauricio2.8`
