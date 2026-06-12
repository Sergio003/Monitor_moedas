# 💱 Monitor de Moedas

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12.x-red?style=for-the-badge&logo=laravel" />
  <img src="https://img.shields.io/badge/PHP-8.x-blue?style=for-the-badge&logo=php" />
  <img src="https://img.shields.io/badge/MariaDB-Database-orange?style=for-the-badge&logo=mariadb" />
  <img src="https://img.shields.io/badge/AwesomeAPI-Cotações-success?style=for-the-badge" />
</p>

<p align="center">
  Aplicação web desenvolvida em <strong>Laravel</strong> para consulta de cotações de moedas em tempo real através da <strong>AwesomeAPI</strong>, com armazenamento completo do histórico de pesquisas realizadas pelos usuários.
</p>

---

# ✨ Funcionalidades

✅ Sistema de autenticação de usuários

✅ Consulta de moedas em tempo real

✅ Integração com a AwesomeAPI

✅ Exibição de valores de compra e venda

✅ Histórico completo de consultas

✅ Registro de data e hora de cada pesquisa

✅ Armazenamento em MySQL/MariaDB

✅ Auditoria individual por usuário

---

# 🖼️ Visão Geral

### 💱 Consulta de Câmbio

Visualize instantaneamente a cotação atualizada de diversos pares de moedas.

### 📊 Histórico de Consultas

Todas as pesquisas ficam registradas para futuras consultas.

### 🔐 Controle de Usuários

Cada histórico fica vinculado exclusivamente ao usuário autenticado.

---

# 🚀 Instalação

## 🪟 Configuração no Windows (Laragon + DBeaver)

### 📦 Softwares Necessários

| Software | Finalidade                      |
| -------- | ------------------------------- |
| Laragon  | Ambiente PHP + MySQL            |
| DBeaver  | Gerenciamento do Banco de Dados |

### 1️⃣ Instalar o Laragon

Baixe a versão Full:

https://laragon.org/download

### 2️⃣ Instalar o DBeaver

Download:

https://dbeaver.io/download

### 3️⃣ Configurar a Conexão

| Configuração | Valor     |
| ------------ | --------- |
| Host         | localhost |
| Porta        | 3306      |
| Usuário      | root      |
| Senha        | (vazia)   |

---

## 🐧 Configuração no Linux (Arch Linux)

### 📦 Instalação dos Pacotes

```bash
sudo pacman -Syu mariadb php php-sqlite dbeaver
```

### ⚙️ Configuração Inicial do MariaDB

```bash
sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

```bash
sudo systemctl enable --now mariadb
```

```bash
sudo mysql_secure_installation
```

### 🔌 Habilitando PDO MySQL

Abra:

```bash
sudo nano /etc/php/php.ini
```

Localize:

```ini
;extension=pdo_mysql
```

Altere para:

```ini
extension=pdo_mysql
```

Salve o arquivo e reinicie os serviços.

### 🗄️ Configuração do DBeaver

| Campo   | Valor                  |
| ------- | ---------------------- |
| Host    | 127.0.0.1              |
| Porta   | 3306                   |
| Usuário | root                   |
| Senha   | Definida anteriormente |

---

# 🛠️ Criação do Banco de Dados

Após conectar o DBeaver ao servidor:

### 1️⃣ Criar Banco

Crie um banco chamado:

```sql
currency_db
```

### 2️⃣ Executar Script SQL

```sql
USE currency_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NULL DEFAULT NULL,
    updated_at TIMESTAMP NULL DEFAULT NULL
);

CREATE TABLE currency_histories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    from_currency VARCHAR(10) NOT NULL,
    to_currency VARCHAR(10) NOT NULL,
    bid_value DECIMAL(10, 4) NOT NULL,
    ask_value DECIMAL(10, 4) NOT NULL,
    consulted_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP NULL DEFAULT NULL,
    updated_at TIMESTAMP NULL DEFAULT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

---

# ⚙️ Configuração do Laravel

### 📄 Criar Arquivo .env

```bash
cp .env.example .env
```

### 🔧 Configurar Banco de Dados

```env
DB_CONNECTION=mariadb
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=currency_db
DB_USERNAME=root
DB_PASSWORD=sua_senha_aqui

SESSION_DRIVER=file
```

> 💡 Se estiver utilizando o Laragon padrão, deixe o campo `DB_PASSWORD` vazio.

### 📦 Instalar Dependências

```bash
composer install
```

### 🔑 Gerar Chave da Aplicação

```bash
php artisan key:generate
```

### 🧹 Limpar Cache de Configuração

```bash
php artisan config:clear
```

---

# ▶️ Executando o Projeto

Inicie o servidor local:

```bash
php artisan serve
```

Acesse:

```text
http://127.0.0.1:8000
```

---

# 📖 Como Utilizar

## 🔐 Login e Cadastro

Ao acessar o sistema, usuários não autenticados serão redirecionados automaticamente para a página de login.

Na tela inicial é possível:

* 👤 Criar uma nova conta
* 🔑 Entrar com uma conta existente

---

## 💱 Consultar Cotações

Selecione um par de moedas disponível.

Exemplos:

* 🇺🇸 USD → 🇧🇷 BRL
* 🇪🇺 EUR → 🇧🇷 BRL
* ₿ BTC → 🇧🇷 BRL

Clique em **Consultar** para visualizar:

* 💵 Valor de Compra (Bid)
* 💰 Valor de Venda (Ask)

Os dados são obtidos em tempo real através da AwesomeAPI.

---

## 📊 Histórico de Consultas

Cada consulta realizada gera automaticamente um registro contendo:

* 👤 Usuário responsável
* 💱 Par de moedas pesquisado
* 💵 Valor de compra
* 💰 Valor de venda
* 📅 Data da consulta
* ⏰ Horário da consulta

---

## 📝 Auditoria de Pesquisas

O sistema mantém uma trilha completa de auditoria, permitindo rastrear todas as consultas realizadas pelos usuários autenticados.

Cada registro permanece associado ao usuário que efetuou a pesquisa.

---

# 🏗️ Tecnologias Utilizadas

| Tecnologia      | Finalidade               |
| --------------- | ------------------------ |
| Laravel         | Framework Backend        |
| PHP             | Linguagem de Programação |
| MariaDB / MySQL | Banco de Dados           |
| Bootstrap       | Interface Responsiva     |
| AwesomeAPI      | Cotações em Tempo Real   |

---

# 📂 Estrutura do Projeto

```text
app/
├── Http/
├── Models/

resources/
├── views/

routes/
├── web.php

database/

public/
```

---

# 🎯 Principais Conceitos Aplicados

* 🔐 Autenticação de Usuários
* 🌐 Consumo de APIs REST
* 🗄️ Banco de Dados Relacional
* 📊 Registro Histórico
* 🧾 Auditoria de Operações
* ⚡ Desenvolvimento Web com Laravel

---

# 👨‍💻 Desenvolvedor

Projeto desenvolvido para fins acadêmicos e aprendizado prático dos conceitos de:

* Laravel
* APIs Externas
* Banco de Dados
* Segurança de Usuários
* Sistemas de Auditoria

⭐ Se este projeto foi útil para você, considere deixar uma estrela no repositório!
