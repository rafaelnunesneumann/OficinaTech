# 🔧 OficinaTech — Documentação de Projeto 👨‍💻

> [!NOTE]
> Projeto e arquitetura de um **sistema de gestão para oficinas mecânicas**, cobrindo o ciclo completo de atendimento: cadastro de clientes e veículos, agendamento, ordens de serviço, orçamentos, estoque de peças, pagamentos e relatórios gerenciais.
> Trabalho **individual** de documentação de projeto — apenas modelagem/diagramação/arquitetura, **sem implementação de código**. Todos os diagramas foram produzidos com **PlantUML**.

---

## 🚧 Status do Projeto

[![Versão](https://img.shields.io/badge/Versão-v1.0-blue?style=for-the-badge)]()
![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)
![PlantUML](https://img.shields.io/badge/PlantUML-31_diagramas-orange?style=for-the-badge&logo=uml&logoColor=white)
![UML](https://img.shields.io/badge/UML-2.5-007ec6?style=for-the-badge)
![C4 Model](https://img.shields.io/badge/C4_Model-Contêineres-007ec6?style=for-the-badge)

---

## 📚 Índice
- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades Modeladas](#-funcionalidades-modeladas)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Arquitetura](#-arquitetura)
  - [Principais diagramas](#principais-diagramas)
- [Artefatos Produzidos](#-artefatos-produzidos)
- [Como Visualizar os Diagramas](#-como-visualizar-os-diagramas)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Documentações utilizadas](#-documentações-utilizadas)
- [Autor](#-autor)
- [Licença](#-licença)

---

## 📝 Sobre o Projeto

O **OficinaTech** nasceu da necessidade de informatizar a operação de oficinas mecânicas, que em geral ainda controlam agendamentos, ordens de serviço e estoque em papel ou planilhas. O projeto documenta, em nível de **engenharia de software**, como seria um sistema web capaz de:

- Eliminar filas e conflitos de agenda com **agendamento online**;
- Dar **transparência ao cliente**, que aprova orçamentos pelo celular e acompanha o andamento do serviço;
- Garantir **controle de estoque** integrado à execução dos serviços;
- Condicionar a **entrega do veículo à quitação do pagamento**, com integração a gateway de cartão;
- Fornecer **relatórios gerenciais** de faturamento e produtividade.

O contexto é **acadêmico** (disciplina de Projeto de Software): o entregável é a documentação completa de projeto — casos de uso, contratos de operação, arquitetura, diagramas de classes, sequência, comunicação, estados e modelo de dados — pronta para servir de base a uma futura implementação.

---

## ✨ Funcionalidades Modeladas

Os 10 casos de uso especificados no projeto:

- 👤 **UC-01 — Manter Cadastro de Clientes e Veículos:** CRUD com vínculo veículo → cliente.
- 📅 **UC-02 — Agendar Serviço:** solicitação e confirmação mediante disponibilidade de vaga e mecânico.
- 📋 **UC-03 — Abrir Ordem de Serviço:** criação da OS a partir do agendamento.
- 🧾 **UC-04 — Elaborar Orçamento:** composição de itens de serviço e peças, com validade de 7 dias.
- ✅ **UC-05 — Aprovar Orçamento:** aprovação/recusa pelo cliente via portal.
- 🔧 **UC-06 — Executar Serviço:** registro de andamento com baixa automática de estoque.
- 💳 **UC-07 — Registrar Pagamento:** cartão via gateway externo, dinheiro/PIX manual.
- 📦 **UC-08 — Gerenciar Estoque de Peças:** entradas de mercadoria e alerta de estoque mínimo.
- 📊 **UC-09 — Gerar Relatórios Gerenciais:** faturamento, produtividade e demanda.
- 📨 **UC-10 — Notificar Cliente:** e-mails automáticos nos eventos do atendimento.

---

## 🛠 Tecnologias Utilizadas

### 📐 Modelagem e Documentação

* **Diagramação:** [PlantUML](https://plantuml.com/)
* **Notações:** UML 2.5 e [C4 Model](https://c4model.com/) (nível de contêineres)
* **Documento:** [Documentação completa em PDF](Trabalho%202%20-%20OficinaTech.docx.pdf)

### 🏗 Stack proposta na arquitetura (não implementada)

* **Front-end:** React (SPA)
* **Back-end:** Java 21 + Spring Boot (API REST em camadas com padrão **Facade**)
* **Banco de Dados:** PostgreSQL 16 (primary + réplica de leitura) com JPA/Hibernate e Flyway
* **Cache/Sessões:** Redis (instâncias *stateless*)
* **Infraestrutura:** **Nginx como Load Balancer**, contêineres Docker
* **Integrações:** Gateway de Pagamento e Serviço de E-mail (externos)

---

## 🏗 Arquitetura

A arquitetura segue o estilo **cliente-servidor em camadas com escalabilidade horizontal**:

- Um **Load Balancer (Nginx)** distribui as requisições HTTPS entre N instâncias idênticas e *stateless* da API (round-robin + health checks), garantindo alta disponibilidade;
- Cada instância é organizada em **4 camadas**: Apresentação (Controllers REST) → **Facade** → Serviços de Negócio → Persistência (Repositories);
- A camada **`OficinaFacade`** (padrão GoF *Facade*) é o ponto de entrada único da lógica de negócio: desacopla os controllers dos serviços internos, orquestra operações multi-serviço e demarca transações;
- O estado fica fora das instâncias: sessões/tokens no **Redis** e dados no **PostgreSQL** (leituras de relatório vão para a réplica), o que permite adicionar/remover instâncias do pool sem impacto.

### Principais diagramas

| Diagrama de Arquitetura | Detalhe da Arquitetura |
| :---: | :---: |
| **Visão de Contêineres (C4)** | **Camadas + Load Balancer + Facade** |
| <img src="diagramas/png/12_arquitetura_c4_container.png" alt="Diagrama de Contêineres C4" width="400px"> | <img src="diagramas/png/13_arquitetura_camadas.png" alt="Visão em camadas com Facade" width="400px"> |
| **Modelo de Dados (ER)** | **Diagrama de Classes** |
| <img src="diagramas/png/31_modelo_er.png" alt="Modelo Entidade-Relacionamento" width="400px"> | <img src="diagramas/png/16_classes.png" alt="Diagrama de Classes" width="400px"> |
| **Implantação (Deploy)** | **Estados da Ordem de Serviço** |
| <img src="diagramas/png/15_implantacao.png" alt="Diagrama de Implantação" width="400px"> | <img src="diagramas/png/29_estados_ordem_servico.png" alt="Diagrama de Estados da OS" width="400px"> |

---

## 📦 Artefatos Produzidos

| Artefato | Quantidade |
| :--- | :---: |
| Casos de uso especificados | 10 |
| Histórias de usuário | 11 |
| Diagramas de Sequência do Sistema (DSS) | 10 |
| Contratos de operações | 9 |
| Diagramas de arquitetura (C4 + camadas) | 2 |
| Diagramas de componentes e implantação | 2 |
| Diagrama de classes | 1 |
| Diagramas de sequência (realização dos UCs) | 10 |
| Diagramas de comunicação | 2 |
| Diagramas de estados | 2 |
| Modelo de dados (ER) | 1 |
| **Total de diagramas PlantUML** | **31** |

---

## 🔍 Como Visualizar os Diagramas

Os 31 fontes `.puml` estão em [`diagramas/`](diagramas/) e os PNGs já renderizados em [`diagramas/png/`](diagramas/png/). Para regerar a partir dos fontes:

* **Online (sem instalação):** cole o conteúdo do `.puml` em <https://www.plantuml.com/plantuml>;
* **VS Code:** instale a extensão *PlantUML* + [Graphviz](https://graphviz.org/download/) e use `Alt+D` para preview;
* **Linha de comando:**

```bash
java -jar plantuml.jar -tpng -o png diagramas/*.puml
```

---

## 📂 Estrutura de Pastas

```
.
├── README.md                          # 📘 Este arquivo.
├── Trabalho 2 - OficinaTech.docx.pdf  # 📄 Documentação completa do projeto (PDF)
└── diagramas/                         # 📜 Fontes PlantUML (31 diagramas .puml)
    ├── 01_casos_de_uso.puml
    ├── 02_dss_uc01_cadastro.puml
    ├── ...
    ├── 31_modelo_er.puml
    └── png/                           # 🖼️ Diagramas renderizados (31 .png)
```

---

## 🔗 Documentações utilizadas

* 📖 **PlantUML:** [Guia de referência oficial](https://plantuml.com/guide)
* 📖 **C4 Model:** [Documentação do C4](https://c4model.com/) e [C4-PlantUML](https://github.com/plantuml-stdlib/C4-PlantUML)
* 📖 **UML:** [Especificação UML 2.5 (OMG)](https://www.omg.org/spec/UML/)
* 📖 **Padrão Facade:** [Refactoring Guru — Facade](https://refactoring.guru/design-patterns/facade)
* 📖 **Spring Boot:** [Documentação oficial](https://docs.spring.io/spring-boot/docs/current/reference/html/) (stack proposta)

---

## 👤 Autor

| 👤 Nome | 🖼️ Foto | :octocat: GitHub |
|---------|----------|-----------------|
| Rafael Nunes Neumann | <div align="center"><img src="https://github.com/rafaelnunesneumann.png" width="70px" height="70px" style="border-radius:50%"></div> | <div align="center"><a href="https://github.com/rafaelnunesneumann">@rafaelnunesneumann</a></div> |

---

## 📄 Licença

Este projeto é distribuído sob a **Licença MIT**.

---