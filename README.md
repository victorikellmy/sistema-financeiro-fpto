# Sistema Financeiro FPTO

> **Repositório vitrine.** O código-fonte é privado e pertence à Fundação Pró-Tocantins. Aqui ficam a visão geral, a arquitetura e as decisões técnicas. As imagens usam somente dados fictícios.

Sistema de gestão financeira da Fundação. Cobre o caminho inteiro de uma despesa: a **solicitação de pagamento**, a aprovação, a fila do financeiro, o pagamento, o comprovante e a **prestação de contas**. Também traz fluxo de caixa, orçamento e as estruturas contábeis (plano de contas e centros de custo).

**Meu papel:** desenvolvi a modelagem, o back-end, as telas, as exportações e a implantação.

---

## ✨ Funcionalidades

| Módulo | O que faz |
|---|---|
| **Solicitações de pagamento** | Abertura, anexos, aprovação e histórico de cada solicitação |
| **Fila financeira** | Fila de trabalho do financeiro, por status |
| **Comprovantes** | Consulta aos comprovantes de pagamento ligados a cada despesa |
| **Fluxo de caixa** | Entradas e saídas previstas e realizadas |
| **Orçamento** | Orçamento previsto e acompanhamento do realizado |
| **Plano de contas e centros de custo** | Estruturas contábeis e rateio |
| **Contabilidade** | Visão contábil dos lançamentos |
| **Prestação de contas** | Consolidação para prestação de contas |
| **Fornecedores e categorias** | Cadastros de apoio |
| **Dashboard e exportação** | Indicadores e exportação em Excel e PDF |

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U[Navegador<br/>Thymeleaf] --> APP
    subgraph Spring Boot 4 - Spring Modulith
      APP[Web] --> M[Módulos: solicitações, fila,<br/>caixa, orçamento, contabilidade]
    end
    M --> DB[(PostgreSQL<br/>Flyway)]
    M --> EV[fpto-commons<br/>erros, paginação e eventos]
    M -->|SFTP| ARQ[Servidor de arquivos]
```

- **Spring Modulith**, com módulos de domínio isolados e verificados em teste
- Usa a biblioteca compartilhada **fpto-commons**: erros no padrão RFC 7807, paginação, ID de correlação e eventos de integração
- Migrações versionadas com Flyway (11 até agora)
- Exportação em Excel (Apache POI) e PDF (OpenPDF)
- Acesso a arquivos no servidor por SFTP (JSch)

---

## 🔐 Segurança

- Spring Security com perfis de acesso
- Telas condicionadas ao perfil (Thymeleaf Extras Security)
- Segredos em variáveis de ambiente

---

## 🧪 Qualidade

- 5 classes de teste, incluindo a verificação da estrutura de módulos
- 25 telas

---

## 🛠️ Stack

`Java 25` `Spring Boot 4` `Spring Modulith` `Spring Security` `JPA` `Flyway` `PostgreSQL` `Thymeleaf` `Apache POI` `OpenPDF` `JSch`

---

## 📸 Telas

*Em breve: capturas com dados fictícios.*

---

Quer ver o sistema funcionando? Faço uma demonstração ao vivo mediante solicitação. Contato no [meu perfil](https://github.com/victorikellmy).
