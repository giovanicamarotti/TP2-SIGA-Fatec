# Técnicas de Programação II — SIGA

Repositório de apresentação das atividades desenvolvidas ao longo do semestre na disciplina **Técnicas de Programação II (TP2)**, do curso de **Desenvolvimento de Software Multiplataforma** da **Fatec de Porto Ferreira**.

As atividades foram propostas semanalmente e abordam a construção incremental de um sistema acadêmico simplificado (SIGA), com foco em orientação a objetos, princípios SOLID e padrões de projeto. Este README reúne os temas trabalhados e aponta para as entregas publicadas no GitHub.

> **Organização:** as atividades com entrega identificada estão descritas e linkadas. As demais são mencionadas pelos temas registrados nos materiais da disciplina.

## Atividades com entrega publicada

### Aula 1 — Fundamentos de orientação a objetos

Refatoração inicial do modelo SIGA, com foco em encapsulamento e herança: atributos privados e validação de estado em `Aluno`, criação da superclasse `Pessoa` para `Aluno` e `Professor`, composição entre `Turma` e `Aluno` e modelagem do domínio.

[Ver repositório AULA_19_08](https://github.com/giovanicamarotti/AULA_19_08)

### Aula 3 — Refatoração com princípios SOLID

Identificação e correção de responsabilidades misturadas em relatórios (SRP), condicionais crescentes para descontos (OCP) e dependência direta de uma implementação concreta de persistência (DIP). A proposta separa formatação, persistência e envio de e-mail, usa polimorfismo para os descontos e injeta uma abstração de repositório em `Matricula`.

[Ver repositório SIGA-refatoracao-SOLID](https://github.com/giovanicamarotti/SIGA-refatoracao-SOLID)

### Aula 4 — Diagrama UML

Modelagem das entidades e relações do domínio em UML, incluindo herança, multiplicidades, interfaces e realizações, além de um diagrama de sequência para o cálculo da mensalidade.

[Ver repositório Diagrama_UML](https://github.com/giovanicamarotti/Diagrama_UML)

### Aula 5 — Simple Factory e Factory Method

Refatoração da criação dos painéis por perfil de usuário. A atividade propõe centralizar a criação com Simple Factory e evoluir para Factory Method, de modo que novos perfis possam ser adicionados por extensão das classes de criação.

[Ver repositório AULA_5](https://github.com/giovanicamarotti/AULA_5)

### Aula 6 — Abstract Factory, Builder e Singleton

Aplicação conjunta de padrões criacionais para manter famílias de objetos de acesso a dados coerentes, construir consultas com passos nomeados e controlar o ponto de acesso ao subsistema.

[Ver repositório Aula06](https://github.com/giovanicamarotti/Aula06)

### Aulas 1 e 2 — Conteúdos e apresentação

O repositório SigaAcademics contém pastas identificadas como `SigaAula01` e `SigaAula02`, destinadas a conteúdos dessas aulas. O repositório não possui README próprio nem descrição detalhada na página pública; por isso, esta entrada registra apenas o conteúdo identificável pela estrutura.

[Ver repositório SigaAcademics](https://github.com/giovanicamarotti/SigaAcademics)

## Demais conteúdos do semestre

Os materiais fornecidos também registram atividades sobre os seguintes temas. Não foi localizado, entre os repositórios públicos identificáveis, um link de entrega específico para cada uma delas:

- **Aula 7:** persistência e padrão DAO; separação entre regra de negócio e acesso a dados.
- **Aula 8:** CRUD completo, validações e consolidação da primeira etapa do SIGA.
- **Aula 10:** Adapter para integrar uma fonte legada e Facade para simplificar o fluxo de matrícula.
- **Aula 11:** Decorator para compor relatórios e Composite para representar estruturas curriculares.
- **Aula 12:** Strategy para políticas de desconto e Observer para notificar eventos de matrícula.
- **Aula 13:** Template Method para emissão de documentos e State para o ciclo de vida da matrícula.

## Visão geral dos conceitos

Ao longo da sequência, o SIGA é usado para discutir encapsulamento, herança, composição, modelagem UML, SRP, OCP, DIP, persistência com DAO, padrões criacionais e padrões estruturais e comportamentais. O objetivo didático é compreender como separar responsabilidades e permitir mudanças no sistema com menor acoplamento.

## Observação sobre as entregas

Os links acima apontam para repositórios públicos do GitHub associados às atividades. As descrições refletem os temas e requisitos registrados nos materiais e páginas dos repositórios; não constituem avaliação ou certificação de todos os critérios de cada atividade.

