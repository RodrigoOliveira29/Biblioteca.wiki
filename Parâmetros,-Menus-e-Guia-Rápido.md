Esta página reúne os parâmetros principais da aplicação, o mapa de navegação entre menus e um resumo rápido de comandos para ajudar durante a sua utilização.

---

## ⏱️ Parâmetros e Regras do Projeto

- **Prazo de requisição no código (`Requisicoes.py`):** **14 dias** a contar da data atual (`date.today() + timedelta(days=14)`).
- **Janela de aviso de prazos (`prazos.py`, `main.py`, `Requisicoes.py`):** **3 dias** (`dias_aviso=3`), com alertas quando faltam até 3 dias, quando o prazo termina hoje ou quando está atrasado.
- **Catálogo inicial (`catalogo.py`):** **10 livros** pré-carregados em memória com campos `id`, `titulo`, `autor`, `genero`, `ano`, `disponivel` e `descricao`.
- **Regras apresentadas no regulamento (`informacoes.py`):** limite de 3 obras em simultâneo, empréstimo normal de 15 dias com possibilidade de renovação por mais 7 dias sem reservas, e suspensão temporária em caso de atraso.

---

## 🗺️ Esquema de Navegação da Aplicação

```text
Arranque (main.py)
├── Sem sessão iniciada
│   ├── 1. Criar conta -> utilizadores.criar_conta()
│   ├── 2. Iniciar sessão -> utilizadores.iniciar_sessao()
│   └── 0. Sair
│
└── Com sessão iniciada (mostra avisos de prazo ao entrar)
    ├── 1. Catálogo -> catalogo.menu_catalogo()
    ├── 2. Requisições -> Requisicoes.menu_requisicoes()
    ├── 3. Favoritos -> favoritos.menu_favoritos(username)
    ├── 4. Prazos -> prazos.menu_prazos()
    ├── 5. Conta -> menu_conta() (alterar dados, terminar sessão, eliminar conta)
    ├── 6. Informações -> informacoes.menu_informacoes()
    └── 0. Sair
```

---

## 🛠️ Guia Rápido (Git e Execução)

### Correr o projeto localmente
```bash
python main.py
```

### Fluxo básico numa branch de trabalho
```bash
git checkout main
git pull origin main
git checkout -b feature/nome-da-tarefa
# fazer alterações no VS Code
git add .
git commit -m "Descricao curta da alteracao"
git push -u origin feature/nome-da-tarefa
```