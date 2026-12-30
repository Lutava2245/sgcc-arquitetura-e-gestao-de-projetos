# SGCC – Sistema de Gestão de Cyber Café

Projeto acadêmico de **arquitetura de software** e **gerenciamento de projetos** concluído e arquivado (2025), desenvolvido na FATEC Praia Grande.

> **Sobre este repositório:** o SGCC não foi implementado. Não há código-fonte: o repositório reúne a modelagem, a documentação de arquitetura e os artefatos de planejamento.

## O problema

Cybercafés que combinam lan house, lanchonete e agendamentos costumam operar com ferramentas separadas ou defasadas. O SGCC propõe uma solução única para cadastro de clientes, reserva de sessões, controle de acesso e consumo por pulseira RFID, pedidos em terminais (kiosks) e pagamento unificado no check-out.

## Etapas do projeto

| Etapa | Foco | Principais entregas |
|---|---|---|
| [Arquitetura](arquitetura/) | Como o sistema seria construído | Documento de arquitetura (visões 4+1), diagramas UML, matriz de requisitos |
| [Gestão de Projetos](gestao-de-projetos/) | Como o projeto seria conduzido | Termo de abertura, escopo, EAP, cronograma e orçamento (referência: PMBOK 6ª ed.) |

## Diferença de escopo entre as etapas

A etapa de Gestão de Projetos usou a Arquitetura como base, mas **ampliou o escopo**. As duas devem ser lidas como versões diferentes do mesmo produto.

| | Arquitetura | Gestão de Projetos |
|---|---|---|
| Visão do produto | Gestão da operação de um cybercafé | Modernização de cybercafés em arenas de e-sports |
| Requisitos funcionais | 15 | 18 na EAP |
| Assistente virtual, sua customização e gestão de planos | Excluídos (ver matriz de requisitos) | Reincluídos em parte dos artefatos |
| E-sports | Não previsto | Previsto nos objetivos e marcos |
| Prazo e orçamento | Não tratados | Planejados e revistos conforme o escopo mudou |

As mudanças de escopo ao longo da etapa de gestão resultaram em **adiamentos e aumentos de orçamento**. Por isso, prazos e valores variam entre os documentos, que registram momentos diferentes do planejamento.

## Arquitetura proposta

- **Estilo:** arquitetura em camadas (apresentação, controle, negócio, persistência, integração e segurança)
- **Back-end:** Java com Spring Boot, exposto como API REST
- **Front-end:** React; aplicativo Android nos kiosks
- **Banco de dados:** PostgreSQL, com servidor de backup replicado
- **Infraestrutura:** AWS e Docker
- **Integrações:** gateway de pagamento (PIX e cartão), validação de CPF e e-mail, leitores RFID

**Metas de qualidade:** resposta abaixo de 1s, disponibilidade de 99,9%, autenticação em duas etapas e conformidade com a LGPD.

### Casos de uso

![Diagrama de casos de uso](arquitetura/assets/anexo-01-casos-de-uso.png)

### Camadas

![Diagrama de camadas](arquitetura/assets/anexo-06-camadas.png)

## Estrutura do repositório

```
sgcc/
├── arquitetura/
│   ├── assets/                  # imagens exportadas do draw.io
│   ├── diagramas/
│   │   ├── comportamentais/     # casos de uso, atividades, sequência
│   │   └── estruturais/         # camadas, classes, componentes, implantação, pacotes
│   ├── documento-de-arquitetura.docx
│   └── matriz-de-requisitos.xlsx
└── gestao-de-projetos/
    ├── assets/                  # imagens da EAP
    ├── termo-de-abertura.docx
    ├── declaracao-de-escopo.docx
    ├── plano-de-gerenciamento-do-escopo.docx
    ├── plano-de-gerenciamento-do-cronograma.docx
    ├── eap.drawio
    ├── dicionario-da-eap.xlsx
    └── lista-de-atividades.xlsx
```

## Como visualizar

- **Imagens:** pastas `assets/`, direto no GitHub.
- **Diagramas editáveis (`.drawio`):** abra em [app.diagrams.net](https://app.diagrams.net).
- **Documentos e planilhas:** baixe e abra no Word/Excel ou no Google Docs/Planilhas.

## Limitações conhecidas

- O DAS prevê um futuro aplicativo Android nos kiosks, mas a declaração de escopo o exclui pela mudança de escopo;
- A lista de atividades não inclui os três requisitos que foram reintroduzidos na EAP;
- A matriz de rastreabilidade citada nos documentos de gestão não foi incluída;
- Alguns documentos citam os nomes de arquivo originais (prefixo `SGCC_`) ou links externos.

## Equipe

| Integrante | Arquitetura | Gestão de Projetos |
| :----: | :-: | :-: |
| [Paulo Gabriel Alves dos Santos](https://github.com/Paulopk0) | ✔ | ✔ |
| [Luan Tavares Felix da Silva](https://github.com/Lutava2245) | ✔ | ✔ |
| [Murillo Lima dos Santos](https://github.com/MurilloLS) | | ✔ |
| [Murilo Furtado da Silva Neto](https://github.com/D0UGH5) | | ✔ |
| [Gabriel Xavier Oliveira](https://github.com/GabrielXavierOliveira) | | ✔ |

## Minha contribuição (Luan Tavares)
- **Documento de arquitetura:** levantamento de requisitos, redação das seções 6.3 a 14, desenvolvimento de diagramas, formatação e padronização do DAS e inclusão dos anexos;
- **Gestão de Projetos:** geração de ideias, coautoria do plano de gerenciamento do escopo, padronização e formatação de documentos.

## Licença

**SGCC (Sistema de Gestão de Cibercafés)** © 2025 pelos integrantes listados na seção [Equipe](#equipe) está licenciado sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org).

[![Licença CC BY 4.0](https://creativecommons.org)](https://creativecommons.org)

## Créditos

Parte dos artefatos de gestão usa modelos do [Escritório de Projetos](https://escritoriodeprojetos.com.br), que pertencem aos respectivos autores.
