Bem-vindo à Wiki oficial do projeto **Biblioteca**, desenvolvida em **Python** no âmbito do **Trabalho Prático 2 (TP2)**. 

Esta aplicação de consola foi concebida para gerir utilizadores, consultar catálogos literários, efetuar requisições, acompanhar prazos, gerir favoritos e consultar informações gerais da biblioteca.

---

## 🚀 Visão Geral da Arquitetura

O projeto encontra-se modularizado por domínio funcional, centralizado pelo ponto de entrada principal:

* `main.py` — Ponto de entrada da aplicação e gestão de menus principais (com e sem sessão)[cite: 12].
* `utilizadores.py` — Registo, autenticação, edição de perfil e eliminação de conta[cite: 12].
* `catalogo.py` — Catálogo de obras literárias e funções de pesquisa/filtro[cite: 12].
* `Requisicoes.py` — Empréstimos ativos, devoluções, histórico e integração com prazos[cite: 12].
* `prazos.py` — Cálculo dinâmico de dias restantes para devolução[cite: 12].
* `favoritos.py` — Gestão da lista pessoal de livros favoritos por utilizador[cite: 12].
* `informacoes.py` — Localização, horários, contactos e regulamento interno da biblioteca[cite: 12].

---

## 👥 Equipa de Desenvolvimento e Módulos

| Elemento | GitHub | Módulo(s) Principal(is) |
| :--- | :--- | :--- |
| **Bernardo Gonçalves** | `@BernardoGoncalves26` | Catálogo e Prazos (`catalogo.py`, `prazos.py`)[cite: 12] |
| **Rodrigo Oliveira** | `@RodrigoOliveira29` | Utilizadores e Favoritos (`utilizadores.py`, `favoritos.py`)[cite: 12] |
| **João Montes** | `@JoaoMontes79` | Requisições e Informações (`Requisicoes.py`, `informacoes.py`)[cite: 12] |

---

## 🛠️ Requisitos de Execução

* **Linguagem:** Python **3.10** ou superior (utiliza *type hints* avançados).
* **Dependências:** Nenhuma biblioteca externa necessária (utiliza apenas a biblioteca standard do Python `datetime`).
* **Sistema Operativo:** Compatível com Windows, Linux e macOS (requer terminal com suporte a UTF-8).

---

## 📌 Links Úteis
* [Repositório GitHub](https://github.com/RodrigoOliveira29/Biblioteca)
* [Ver Código Fonte no Ramo Main](https://github.com/RodrigoOliveira29/Biblioteca/tree/main)
