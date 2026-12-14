# HelpClinic – Sistema de Autenticação Web com Flask  

## Descrição  
Este projeto é uma aplicação web simples construída com **Flask** que oferece cadastro e login de usuários.  
Ele protege as rotas usando **JWT** armazenado em cookies, validações de e‑mail e senha, e armazena os usuários em um banco de dados MySQL.  

## Funcionalidades  
- **Cadastro de usuários** com senha criptografada usando **bcrypt**.  
- **Login** com formulário protegido por **CSRF** (Flask‑WTF).  
- **Validação** de e‑mail e força da senha (mínimo 8 caracteres, ao menos uma letra maiúscula e um número).  
- **Proteção de rotas** mediante decorador `@token_required` que verifica o token JWT.  
- **Redirecionamento** da página inicial para a área protegida (`HelpClinic`) quando o usuário já está autenticado.  
- **Tratamento de erros** customizados (páginas 404 e 500).  
- **Interface** com estilos CSS e scripts JavaScript para animações, scroll suave e alertas.  

## Tecnologias  
| Camada | Tecnologia / Biblioteca |
|--------|--------------------------|
| Backend | Python 3, Flask, Flask‑WTF, PyJWT, bcrypt, mysql‑connector‑python |
| Segurança | CSRF protection, JWT, variáveis de ambiente (`python-dotenv`) |
| Banco de Dados | MySQL |
| Frontend | HTML5, CSS3, JavaScript (ES6) |
| Outros | logging (padrão Python) |

## Como executar a aplicação  

> **Pré‑requisitos**  
> - Python 3 instalado  
> - MySQL disponível e credenciais configuradas em um arquivo `.env` (variáveis: `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `SECRET_KEY`, `JWT_SECRET_KEY`)  

```bash
# 1. Clonar o repositório
git clone <url-do-repositorio>
cd <pasta-do-repositorio>

# 2. Criar e ativar um ambiente virtual (opcional, mas recomendado)
python -m venv venv
source venv/bin/activate   # Linux/macOS
venv\Scripts\activate      # Windows

# 3. Instalar as dependências
pip install -r requirements.txt   # caso exista
# Se não houver requirements.txt, instalar manualmente:
pip install flask flask-wtf python-dotenv pyjwt bcrypt mysql-connector-python

# 4. Definir as variáveis de ambiente (arquivo .env)
# Exemplo de .env (não incluir no repositório):
# DB_HOST=localhost
# DB_PORT=3306
# DB_USER=seu_usuario
# DB_PASSWORD=sua_senha
# DB_NAME=helpclinic
# SECRET_KEY=chave_secreta_aleatoria
# JWT_SECRET_KEY=outra_chave_secreta

# 5. Iniciar o servidor
python main.py
```

A aplicação será iniciada em `http://127.0.0.1:5000/` (modo debug habilitado).

## Estrutura de pastas (resumida)

```
.
├── app.py                # Configuração central da aplicação Flask
├── main.py               # Entrypoint que executa o servidor
├── routes.py             # Definição das rotas, autenticação e lógica de negócio
├── forms.py              # Formulário de login (Flask‑WTF)
├── DB_data.py            # Conexão e cursor ao MySQL
├── login/
│   ├── cadastrar.py      # Classe Usuário e lógica de cadastro
│   └── validação.py      # (não exibido) validações auxiliares
├── static/
│   ├── css/
│   │   ├── auth.css
│   │   ├── errors.css
│   │   ├── home.css
│   │   ├── main.css
│   │   ├── style_cadastro.css
│   │   ├── style_login.css
│   │   └── style_site.css
│   ├── img/
│   │   ├── cadastro.png
│   │   └── login.png
│   └── js/
│       └── main.js
└── templates/
    ├── 404.html
    ├── 500.html
    ├── cadastro.html
    ├── index.html
    └── login.html
```

---  

> **Observação:** O projeto depende de variáveis de ambiente seguras. Caso as chaves `SECRET_KEY` ou `JWT_SECRET_KEY` não sejam definidas, a aplicação aborta com erro explícito.  

---  

*Este README foi elaborado exclusivamente a partir dos arquivos presentes no repositório, sem informações adicionais.*
