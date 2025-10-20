# 📚 Guia Prático de Git e GitHub para Desenvolvedores

Este repositório é um manual que criei para consolidar e partilhar o conhecimento sobre os conceitos e comandos essenciais do Git e GitHub, com base nos meus estudos (especialmente nos vídeos do canal RBtech).

O documento abaixo (`README.md`) serve como um **guia rápido e resumido** com os comandos mais importantes.

**➡️ Para o conteúdo completo e detalhado (manual com 20 páginas), por favor, acesse o documento PDF:**
### [**Manual de GIt e Github.pdf**](./Manual%20de%20GIt%20e%20Github.pdf)

---

## 📖 Sumário (Versão Resumida)

1.  [O que é Git?](#1-o-que-é-git)
2.  [Diagrama do Fluxo de Trabalho](#2-diagrama-do-fluxo-de-trabalho)
3.  [Comandos Básicos do Terminal](#3-comandos-básicos-do-terminal)
4.  [Estrutura Inicial (Configuração)](#4-estrutura-inicial-e-configuração)
5.  [Ignorar Arquivos (.gitignore)](#5-ignorar-arquivos-gitignore)
6.  [Comparando Arquivos (git diff)](#6-comparando-arquivos-git-diff)
7.  [Histórico de Commits (git log)](#7-histórico-de-commits-git-log)
8.  [Revertendo e Corrigindo Alterações](#8-revertendo-e-corrigindo-alterações)
9.  [Gerenciando Arquivos (rm, mv)](#9-gerenciando-arquivos)
10. [Tags: Marcando Versões](#10-tags-marcando-versões-importantes)
11. [Branches: Trabalhando com Ramificações](#11-branches-trabalhando-com-ramificações)
12. [Repositórios Remotos (GitHub)](#12-trabalhando-com-repositórios-remotos)
13. [SSH: Autenticação Segura](#13-o-que-é-ssh-e-por-que-usá-lo)
14. [Trabalho Colaborativo (Forks & Upstream)](#14-trabalho-colaborativo-no-github)
15. [Lista Rápida de Comandos Essenciais](#15-lista-rápida-de-comandos-essenciais)

---

## 1. O que é Git?
O Git é um sistema de controle de versão distribuído, gratuito e de código aberto. Ele foi projetado para gerir tudo, desde projetos pequenos até os muito grandes, com velocidade e eficiência. O seu objetivo é rastrear as alterações no código-fonte ao longo do tempo.

## 2. Diagrama do Fluxo de Trabalho
O Git opera com três "áreas" principais no seu computador local:

* **Working Directory (Área de Trabalho):** Os ficheiros que você está a ver e a editar.
* **Staging Area (Área de Preparação):** Um estado intermediário onde você agrupa as alterações que farão parte do próximo "commit".
* **Local Repository (Repositório Local / .git):** O seu "banco de dados" local com todo o histórico de commits (versões salvas) do projeto.

O fluxo é:
`Working Directory` → `(git add)` → `Staging Area` → `(git commit)` → `Local Repository`

---

## 3. Comandos Básicos do Terminal
* `ls`: Lista os ficheiros e diretórios.
* `ls -a`: Lista todos os ficheiros, incluindo os ocultos (como o `.git`).
* `cd <nome_da_pasta>`: Entra num diretório.
* `cd ..`: Volta um diretório.
* `pwd`: Mostra o caminho do diretório atual.
* `clear` (ou `Ctrl+L`): Limpa a tela do terminal.

---

## 4. Estrutura Inicial e Configuração
Antes de tudo, configure o seu nome e e-mail:
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"
