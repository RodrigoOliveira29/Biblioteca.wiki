Bem-vindo à Wiki oficial do projeto **Biblioteca**, desenvolvida em **Python** no âmbito do **Trabalho Prático 2 (TP2)**. 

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

| Elemento | GitHub | Módulo(s) Principal(is) |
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
