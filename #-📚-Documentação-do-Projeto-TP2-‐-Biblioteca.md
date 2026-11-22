Bem-vindo à Wiki oficial do projeto **Biblioteca**, desenvolvida em **Python** no âmbito do **Trabalho Prático 2 (TP2)** . 

Esta aplicação de consola foi concebida para gerir utilizadores, consultar catálogos literários, efetuar requisições, acompanhar prazos, gerir favoritos e consultar informações gerais da biblioteca.

---

## 🚀 Visão Geral da Arquitetura

O projeto encontra-se modularizado por domínio funcional, centralizado pelo ponto de entrada principal:

* `main.py` — Ponto de entrada da aplicação e gestão de menus principais (com e sem sessão).
* `utilizadores.py` — Registo, autenticação, edição de perfil e eliminação de conta.
* `catalogo.py` — Catálogo de obras literárias e funções de pesquisa/filtro.
* `Requisicoes.py` — Empréstimos ativos, devoluções, histórico e integração com prazos.
* `prazos.py` — Cálculo dinâmico de dias restantes para devolução.
* `favoritos.py` — Gestão da lista pessoal de livros favoritos por utilizador.
* `informacoes.py` — Localização, horários, contactos e regulamento interno da biblioteca.

---

## 👥 Equipa de Desenvolvimento e Módulos

| Elemento | GitHub | Módulos Principais |
| :--- | :--- | :--- |
| **Bernardo Gonçalves** | `@BernardoGoncalves26` | Catálogo e Prazos (`catalogo.py`, `prazos.py`) |
| **Rodrigo Oliveira** | `@RodrigoOliveira29` | Utilizadores e Favoritos (`utilizadores.py`, `favoritos.py`) |
| **João Montes** | `@JoaoMontes79` | Requisições e Informações (`Requisicoes.py`, `informacoes.py`) |

---

## 🛠️ Requisitos de Execução

* **Linguagem:** Python **3.10** ou superior (utiliza *type hints* avançados).
* **Dependências:** Nenhuma biblioteca externa necessária (utiliza apenas a biblioteca standard do Python `datetime`).
* **Sistema Operativo:** Compatível com Windows, Linux e macOS (requer terminal com suporte a UTF-8).

---

## 📌 Links Úteis
* [Repositório GitHub](https://github.com/RodrigoOliveira29/Biblioteca)
* [Ver Código Fonte no Ramo Main](https://github.com/RodrigoOliveira29/Biblioteca/tree/main)

---

## 💾 Gestão de Dados e Estruturas em Memória (Adicional Técnico)

Como a aplicação corre inteiramente em consola sem recurso a bases de dados externas, todo o estado do sistema é gerido de forma dinâmica em tempo de execução através de estruturas de dados nativas do Python:
- **Listas e Dicionários (`list[dict]`):** Utilizados para armazenar o catálogo de livros, contas de utilizadores registados, histórico de requisições ativas e listas de favoritos individuais.
- **Validação de Tipos (*Type Hints*):** O código faz uso extensivo de anotações de tipos e uniões (`list[dict] | None`, `date | None`) para garantir maior segurança, legibilidade e compatibilidade com versões modernas do Python (3.10+).

---

## 🌿 Metodologia de Trabalho e Fluxo Git

O desenvolvimento deste trabalho prático seguiu uma metodologia estruturada em equipa, garantindo a separação de responsabilidades através de *feature branches*:
1. **Ramo Principal (`main`):** Contém sempre o código estável, testado e integrado de todos os módulos.
2. **Ramos de Funcionalidade (`feature/*`):** Cada membro desenvolveu as suas respetivas tarefas de forma isolada (ex: `feature/utilizadores`, `feature/catalogo-consultas`, `feature/requisicoes`, `feature/prazos-devolucao`, `feature/favoritos`, `feature/funcionalidades-adicionais`).
3. **Integração:** A fusão de código foi efetuada através de *Pull Requests* e resolução colaborativa de conflitos no terminal e no VS Code.