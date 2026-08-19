# Projeto AWS — Serviços em Nuvem

## Sobre o projeto

Este projeto faz parte de uma atividade acadêmica desenvolvida em equipe, com o objetivo de pesquisar e apresentar diferentes serviços oferecidos pela **Amazon Web Services (AWS)**.

A proposta da atividade foi dividir os temas entre os alunos. Cada aluno ficou responsável por escolher um serviço da AWS, pesquisar sobre seu funcionamento, vantagens, benefícios e utilização, e desenvolver uma página web para apresentar essas informações.

As páginas desenvolvidas nesta etapa serão posteriormente integradas a uma **página Home principal**, formando um site único com informações sobre diferentes serviços de computação em nuvem da AWS.

## Objetivo

O objetivo é unir a pesquisa sobre **computação em nuvem** com a aplicação prática dos conhecimentos de **HTML e CSS**, criando páginas informativas, organizadas e com identidade visual padronizada.

A atividade também permite praticar:

- Estruturação de páginas com HTML5;
- Estilização utilizando CSS3;
- Organização de arquivos;
- Criação de páginas informativas;
- Padronização visual entre diferentes páginas;
- Desenvolvimento de conteúdo para integração em um projeto maior;
- Trabalho colaborativo entre os integrantes da equipe.

## Serviços apresentados

Nesta etapa foram desenvolvidas páginas sobre os seguintes serviços da AWS:

### AWS Control Tower

Página dedicada ao **AWS Control Tower**, apresentando seu funcionamento, painel de controle e sua importância para organizar e administrar ambientes AWS de forma centralizada.

### AWS IoT Core

Página dedicada ao **AWS IoT Core**, serviço utilizado para conectar dispositivos à nuvem, permitindo a comunicação entre dispositivos e serviços da AWS e o processamento dos dados coletados.

### AWS Systems Manager

Página dedicada ao **AWS Systems Manager**, ferramenta que auxilia no gerenciamento e monitoramento de recursos e servidores em ambientes AWS.

### AWS Trusted Advisor

Página dedicada ao **AWS Trusted Advisor**, ferramenta que analisa o ambiente AWS e apresenta recomendações relacionadas a custos, desempenho, segurança e boas práticas.

### AWS Well-Architected Tool

Página dedicada ao **AWS Well-Architected Tool**, utilizada para avaliar arquiteturas de aplicações em nuvem com base nas boas práticas do AWS Well-Architected Framework.

## Tecnologias utilizadas

- **HTML5** — estruturação das páginas;
- **CSS3** — estilização e identidade visual;
- **AWS** — tema central das pesquisas;
- **Git/GitHub** — organização e compartilhamento do projeto.

## Estrutura do projeto

```text
flavioAWS/
│
├── aws-control-tower.html
├── aws-iot-core.html
├── aws-systems-manager.html
├── aws-trusted-advisor.html
├── aws-well-architected-tool.html
├── style.css
└── README.md
```

Cada arquivo HTML representa uma página específica sobre um serviço da AWS. O arquivo `style.css` concentra a estilização utilizada pelas páginas.

## Integração com a página Home

As páginas desta etapa foram desenvolvidas para fazer parte de uma estrutura maior. A proposta é que a **Home principal** apresente os diferentes serviços da AWS e permita ao visitante acessar cada página individualmente.

A estrutura final poderá ser organizada da seguinte maneira:

```text
                         HOME
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
  Control Tower       AWS IoT Core     Systems Manager
        │
        ├──────────────────┐
        ▼                  ▼
 Trusted Advisor   Well-Architected Tool
```

Dessa forma, cada página desenvolvida pelos alunos poderá ser incorporada ao projeto principal, mantendo uma identidade visual semelhante e facilitando a navegação entre os conteúdos.

## Proposta da atividade

A atividade busca demonstrar que diferentes serviços podem fazer parte de um mesmo ecossistema de computação em nuvem e, ao mesmo tempo, proporcionar uma experiência prática de desenvolvimento web.

Cada integrante contribui com uma parte do projeto, e a união dessas partes resulta em um site completo sobre serviços da AWS.

## Como visualizar as páginas

1. Baixe ou clone o projeto.
2. Abra a pasta `flavioAWS`.
3. Abra qualquer arquivo `.html` em um navegador.
4. Para uma melhor experiência durante o desenvolvimento, o projeto pode ser aberto no **Visual Studio Code** utilizando uma extensão como o **Live Server**.

## Conclusão

O desenvolvimento destas páginas permitiu conhecer melhor alguns dos serviços oferecidos pela AWS e, ao mesmo tempo, colocar em prática conhecimentos de desenvolvimento web.

A proposta também demonstra a importância da organização e da padronização quando diferentes pessoas trabalham em partes de um mesmo projeto.

Esta etapa representa uma parte do projeto maior, que será posteriormente integrada à **página Home principal**, formando um portal com informações sobre diferentes serviços de computação em nuvem da AWS.
