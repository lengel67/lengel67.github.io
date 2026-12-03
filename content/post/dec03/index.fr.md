---
title: Git et Hugo
description:
date: 2026-12-03
draft : false
slug: template031226
image:
categories:
    - Divers
tags:
    - git
weight: 1       
---

## git

Paramètres globaux (nom et mail)

```bash
git config --global user.name "John Doe"
```

```bash
git config --global user.email johndoe@example.com
```

### Initialisation

Cloner

```bash
git clone <url>
```

Initialiser

```bash
git init
```

### Add

```bash
git add .
```

### Commit

```bash
git commit -m "commit message"
```

### Push/Pull/Fetch

```bash
git pull
```

```bash
git push origin main
```

```bash
git fetch origin main
```

https://git-scm.com/cheat-sheet.pdf

## Création clés SSH pour Github/Gitlab

https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

## Création de ce site

Sous windows pour installer Hugo, le plus simple est de passer par scoop.

1. Installer scoop : https://scoop.sh/

```bash
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

2. Installer Hugo

```bash
scoop install main/hugo-extended
scoop install main/go
scoop install main/sass
```

3. Cloner le thème

https://github.com/CaiJimmy/hugo-theme-stack-starter
