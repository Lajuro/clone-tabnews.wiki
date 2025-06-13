# 🐘 Instalando e Configurando o `psql` no Linux (PostgreSQL CLI)

Se você quer acessar o PostgreSQL direto pelo terminal, o comando mágico é o `psql`. Esse é o **cliente de linha de comando oficial** do Postgres e te permite conectar, criar tabelas, executar queries e muito mais.

Este guia vai te mostrar **como instalar, configurar e começar a usar o `psql` no Linux**, passo a passo.

- - -

## 🧰 O que é o `psql`?

`psql` é uma ferramenta que permite interagir com bancos PostgreSQL diretamente pelo terminal.

Com ele, você pode:

-   Acessar um banco local ou remoto
    
-   Executar comandos SQL (SELECT, INSERT, etc.)
    
-   Gerenciar usuários, permissões e bancos
    
-   Fazer queries rapidinho sem precisar de interface gráfica
    

- - -

## 🐧 Instalando no Linux

### 📦 Para distribuições baseadas no **Debian/Ubuntu**:

```bash
sudo apt update
sudo apt install postgresql-client -y
```

Isso vai instalar apenas o cliente, **sem o servidor** (ideal se você só quer se conectar a um banco externo ou container).

- - -

### 📦 Para distribuições baseadas no **Arch (Manjaro, EndeavourOS, etc.)**:

```bash
sudo pacman -S postgresql
```

- - -

### 📦 Para distribuições baseadas no **Fedora/RHEL/CentOS**:

```bash
sudo dnf install postgresql
```

- - -

## 🤔 Como saber se funcionou?

Depois da instalação, você pode verificar se o `psql` está disponível com:

```bash
psql --version
```

Se aparecer algo como `psql (PostgreSQL) 16.0`, então deu tudo certo!

- - -

## 🔌 Conectando ao PostgreSQL

Se você está rodando um container com PostgreSQL (como configuramos anteriormente com Docker), a forma mais comum de conectar é:

```bash
psql -h localhost -p 5432 -U postgres
```

Explicando os parâmetros:

-   `-h`: o host (localhost, no caso)
    
-   `-p`: a porta (5432, padrão do Postgres)
    
-   `-U`: o nome do usuário (geralmente `postgres`)
    

Ele vai pedir a senha, que você definiu no `POSTGRES_PASSWORD` do `compose.yaml`.

- - -

## 💡 Dica: usando variável de ambiente para a senha

Se quiser automatizar o login e evitar digitar a senha toda vez, você pode usar a variável `PGPASSWORD` assim:

```bash
PGPASSWORD=local psql -h localhost -p 5432 -U postgres
```

> 📌 Substitua `"local"` pela senha que você definiu no Docker.

- - -

## ✍️ Exemplos de uso

Com o `psql` aberto, você pode executar comandos SQL, como:

```sql
CREATE DATABASE teste;
\c teste -- conecta na base teste
CREATE TABLE usuarios (
  id SERIAL PRIMARY KEY,
  nome TEXT NOT NULL
);
INSERT INTO usuarios (nome) VALUES ('Roberto');
SELECT * FROM usuarios;
```

- - -

## 🚪 Saindo do psql

Para sair do terminal interativo do `psql`, digite:

```bash
\q
```

- - -

## 🛠 Erros comuns e como resolver

Erro | Possível solução -- | -- psql: command not found | O psql não está instalado ou não está no PATH. Instale com os comandos acima. FATAL: password authentication failed | Verifique se a senha passada com PGPASSWORD está correta. could not connect to server: Connection refused | O container Postgres pode não estar rodando. Use docker ps para checar.

- - -

## 🧪 Teste rápido com Docker

Se você configurou seu PostgreSQL com Docker (como no guia anterior), rode o comando abaixo no terminal e veja se conecta:

```bash
PGPASSWORD=local psql -h localhost -p 5432 -U postgres
```

Se abrir o terminal do `psql`, deu certo! 🙌