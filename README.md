# Linux Projeto 1 - IaC
Este repositório contém o primeiro projeto prático do curso de Linux Fundamentals da DIO, com foco em infraestrutura como código (IaC) usando Shell Script.
Obs: Este Readme foi atualizado com ajuda de IA, revisado pelo autor.

## Objetivo

O projeto automatiza a criação de usuários, grupos, diretórios e permissões em um ambiente Linux, seguindo uma estrutura básica de organização de acesso para diferentes áreas administrativas.

## Arquivo principal

O script principal está em [usuarios.sh](usuarios.sh) e realiza as seguintes ações:

- Criação dos diretórios `/publico`, `/adm`, `/ven` e `/sec`
- Criação dos grupos `GRP_ADM`, `GRP_VEN` e `GRP_SEC`
- Criação dos usuários `carlos`, `maria`, `joao`, `debora`, `sebastiana`, `roberto`, `josefina`, `amanda` e `rogerio`
- Associação de cada usuário ao grupo correspondente
- Definição de permissões e propriedade dos diretórios

## Tecnologias/Comandos utilizados

O script é escrito em Bash e utiliza comandos do Linux como `mkdir`, `groupadd`, `useradd`, `chown`, `chmod` e `openssl` para gerar senhas com hash seguro.

## Observação

Este projeto é uma implementação prática de fundamentos de Linux e administração de usuários, com uso de automação para provisionar um ambiente inicial de acesso e organização de diretórios.
