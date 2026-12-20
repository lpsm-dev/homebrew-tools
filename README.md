<!-- BEGIN_DOCS -->
<div align="center">

<a name="readme-top"></a>

Hello Human 👽! Bem-vindo ao meu repositório 👋

<img src="https://github.com/lpsm-dev/lpsm-dev/blob/main/.github/assets/homebrew.jpeg" width="350"/>

<br>
<br>

Aqui você encontrará **meus pacotes Homebrew** para a **instalação de ferramentas que eu criei**. Fique à vontade para explorar, colaborar e compartilhar 🚀

[![Commitizen friendly](https://img.shields.io/badge/commitizen-friendly-brightgreen.svg)](https://www.conventionalcommits.org/en/v1.0.0/)
[![Semantic Release](https://img.shields.io/badge/%20%20%F0%9F%93%A6%F0%9F%9A%80-semantic--release-e10079.svg)](https://semantic-release.gitbook.io/semantic-release/usage/configuration)
[![Built with Devbox](https://jetpack.io/img/devbox/shield_galaxy.svg)](https://jetpack.io/devbox/docs/contributor-quickstart/)

</div>

# Sumário

<details>
  <summary><strong>Expandir</strong></summary>

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Visão Geral](#vis%C3%A3o-geral)
  - [Objetivo](#objetivo)
  - [Contexto e Motivação](#contexto-e-motiva%C3%A7%C3%A3o)
- [Homebrew](#homebrew)
  - [O que é?](#o-que-%C3%A9)
  - [Taps](#taps)
- [Instalação](#instala%C3%A7%C3%A3o)
- [Contribuição](#contribui%C3%A7%C3%A3o)
- [Versionamento](#versionamento)
- [Troubleshooting](#troubleshooting)
- [Show your support](#show-your-support)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<p align="right">(<a href="#readme-top">back to top</a>)</p>

</details>

# Visão Geral

## Objetivo

Nesse repositório, você encontrará uma coleção de **Homebrew Taps**, que permitem instalar soluções desenvolvidas por mim e que não estão disponíveis no repositório oficial do Homebrew.

## Contexto e Motivação

Minha maior motivação é compartilhar pacotes personalizados que eu desenvolvi e que desejo instalar a partir do Homebrew, além de fornecer uma plataforma para colaboração e contribuição com outros desenvolvedores.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Homebrew

## O que é?

O Homebrew é um gerenciador de pacotes para macOS (ou Linux), que permite instalar e gerenciar aplicativos e ferramentas de forma simples e eficiente a partir do seu terminal.

## Taps

As **Taps** são repositórios de terceiros que fornecem pacotes instaláveis (fórmulas) gerenciados pelo Homebrew. Elas permitem que você instale pacotes adicionais que não estão disponíveis no repositório oficial do Homebrew.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Instalação

O tap [lpsm-dev/tools](https://github.com/lpsm-dev/homebrew-tools) contém a [fórmula do Loli](formula/loli.rb).

Use o exemplo abaixo apenas em volumes que tratam maiúsculas e minúsculas como equivalentes. O tap usa `formula/` e o Homebrew procura `Formula/`. Em volumes que distinguem as duas grafias, comuns no Linux, a fórmula pode não ser encontrada. Nesse caso, use a validação local com Ruby descrita abaixo.

Confira a versão e a origem do binário antes de instalar.

```sh
brew tap lpsm-dev/tools
brew info lpsm-dev/tools/loli
brew install lpsm-dev/tools/loli
loli --help
```

A fórmula foi gerada pelo GoReleaser e aponta para uma release histórica em `ci-monk/loli`. Se o download falhar, confira a URL da sua arquitetura e as [releases do projeto](https://github.com/lpsm-dev/loli/releases). Preserve a verificação do checksum.

Para conferir apenas a sintaxe no clone, rode `ruby -c formula/loli.rb`. O resultado esperado é `Syntax OK`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Contribuição

Instale Task, Lefthook, Gitleaks, Ruby e actionlint. Para usar os [hooks locais](.lefthook/README.md), instale também Python 3, Commitizen (`cz`) e yamllint. Execute `task hooks` uma vez por clone. Antes do commit, `task staged` verifica espaços em branco e segredos nas alterações preparadas. Antes do push, `task check` executa as verificações do projeto.

Gostaria de contribuir? Isso é ótimo! Temos um guia de contribuição para te ajudar. Clique [aqui](CONTRIBUTING.md) para lê-lo.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Versionamento

Para verificar o histórico de mudanças do projeto, acesse o arquivo [histórico de commits](https://github.com/lpsm-dev/homebrew-tools/commits/main/).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Troubleshooting

Se você tiver algum problema, abra uma [issue](https://github.com/lpsm-dev/homebrew-tools/issues/new/choose) nesse projeto.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

# Show your support

<div align="center">

Dê uma ⭐️ para este projeto se ele te ajudou!

<img src="https://github.com/lpsm-dev/lpsm-dev/blob/0062b174ec9877e6dfc78817f314b4a0690f63ff/.github/assets/yoda.gif" width="225"/>

<br>
<br>

Feito com 💜 pelo **Time de DevOps** :wave: inspirado no [readme-md-generator](https://github.com/kefranabg/readme-md-generator)

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>
<!-- END_DOCS -->

## Publicação

Execute [Manual - Release](.github/workflows/_release.yaml) na `main`. O fluxo calcula a versão pelos commits, cria a tag e publica as notas no GitHub Releases com o token temporário do repositório. O changelog vai para uma branch separada. A App abre o PR para revisão e o CI precisa passar antes do merge. Integre o PR anterior antes de publicar outra versão.

O release do tap não altera fórmulas nem os checksums dos pacotes. Para validar a configuração sem publicar, use `task check` com Python 3 e actionlint.
