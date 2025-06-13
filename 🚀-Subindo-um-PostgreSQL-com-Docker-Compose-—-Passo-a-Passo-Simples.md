## 🧠 Introdução

Se você quer rodar um banco PostgreSQL no seu projeto usando Docker Compose, esse guia é pra você. A ideia é deixar tudo simples e prático. Vamos criar um arquivo `compose.yaml` que configura o container com tudo o que ele precisa.

👉 Dica de organização: é comum criar uma pastinha chamada `infra` no seu projeto pra colocar esse tipo de coisa. Assim, seu projeto fica organizado e cada coisa no seu lugar.

> 💡 **Ah, e depois que subir o banco, você vai precisar de alguma forma de acessá-lo**. Pode usar uma interface gráfica como o DBeaver, mas também dá pra acessar direto do terminal com o `psql`.
> Se quiser aprender a instalar e usar o `psql` no Linux, tem um guia completo neste mesmo Wiki:
> 🔗 [[🐘 Instalando e Configurando o psql no Linux (PostgreSQL CLI)](https://github.com/Lajuro/clone-tabnews/wiki/%F0%9F%90%98-Instalando-e-Configurando-o-psql-no-Linux-(PostgreSQL-CLI))](https://github.com/Lajuro/clone-tabnews/wiki/%F0%9F%90%98-Instalando-e-Configurando-o-psql-no-Linux-%28PostgreSQL-CLI%29)

## 🔍 Escolhendo a imagem do PostgreSQL no Docker Hub

Acesse o Docker Hub e procure pela imagem oficial do Postgres:
[https://hub.docker.com/\_/postgres](https://hub.docker.com/_/postgres)

Lá você vai ver várias versões disponíveis. A que vamos usar aqui é:

```
postgres:16.0-alpine3.18
```

💡 **Por que essa?**
Porque o `alpine` é uma versão super leve do Linux, com menos de 10MB. Isso faz com que a imagem do container fique mais enxuta e rápida de subir. Mas se quiser usar outra versão mais nova, fica à vontade — só garanta que seja `alpine` se quiser leveza.

---

## 🛠 Criando o arquivo `compose.yaml`

Se ainda não criou, faça um arquivo chamado `compose.yaml` dentro da pasta `infra`.

> 📌 Dica importante: YAML não aceita tabulação com `TAB`, apenas com **espaços**. Se sua IDE estiver configurada para transformar `TAB` em espaços, então está tudo certo.

A primeira coisa no arquivo é definir os serviços que vão rodar. Aqui vamos chamar o serviço de `database`, mas você pode usar o nome que quiser:

```yaml
services:
  database:
    ...
```

### 🧾 Sobre nomes de serviços

#### ✅ O que é permitido:

* letras minúsculas (`a-z`)
* números (`0-9`)
* underline (`_`)
* hífen (`-`)

Exemplos válidos:

```yaml
services:
  postgres:
  my_database:
  api-server:
```

#### ⚠️ Boas práticas:

* Prefira letras minúsculas
* Use hífen para separar palavras (`-`)
* Nomes curtos e descritivos ajudam na leitura

#### ❌ O que evitar:

* Espaços
* Caracteres especiais como `@`, `#`
* Letras maiúsculas (funcionam, mas fogem do padrão e causam confusão)

---

## 🖼 Definindo a imagem do container

Agora vamos definir qual imagem usar:

```yaml
services:
  database:
    image: "postgres:16.0-alpine3.18"
```

> Você pode trocar pela versão que quiser, desde que esteja disponível no Docker Hub.

---

## 🔐 Configurando variáveis de ambiente

O PostgreSQL exige pelo menos uma variável obrigatória: a senha. Isso é feito dentro do `environment`.

```yaml
services:
  database:
    image: "postgres:16.0-alpine3.18"
    environment:
      POSTGRES_PASSWORD: "local"
```

📝 Nesse caso, a senha que definimos é `"local"`. Você pode trocar por qualquer outra que quiser, só lembre depois na hora de conectar ao banco.

---

## 🌐 Expondo a porta do PostgreSQL

Por padrão, o PostgreSQL roda na porta `5432`. A gente precisa liberar essa porta do container pra poder acessá-la de fora (do nosso computador, por exemplo).

```yaml
services:
  database:
    image: "postgres:16.0-alpine3.18"
    environment:
      POSTGRES_PASSWORD: "local"
    ports:
      - "5432:5432"
```

📌 Explicando:
O formato é sempre `porta_externa:porta_interna`.

* `5432:5432` significa: "quero que o que roda na porta 5432 **dentro** do container fique acessível pela mesma porta 5432 **fora** do container".

> Você também pode escrever assim: `- 5432:5432` (sem aspas). Funciona igual.

---

## ✅ Arquivo completo `compose.yaml`

```yaml
services:
  database:
    image: "postgres:16.0-alpine3.18"
    environment:
      POSTGRES_PASSWORD: "local"
    ports:
      - "5432:5432"
```

---

## ▶️ Rodando o container

Com o `compose.yaml` pronto, é hora de subir o banco de dados. Rode o seguinte comando no terminal:

```bash
docker compose -f infra/compose.yaml up -d
```

🔍 Explicando:

* `docker compose`: inicia o Docker Compose
* `-f infra/compose.yaml`: informa o caminho do arquivo
* `up`: sobe o container
* `-d`: roda em segundo plano (não trava o terminal)

Se tudo estiver certo, seu banco estará rodando! 🎉

---

## 🛑 Parando o container

Quando quiser parar o banco, rode:

```bash
docker compose -f infra/compose.yaml down
```

Isso vai parar e remover os containers e as redes criadas.

---

## 👀 Verificando containers ativos

Você pode usar os seguintes comandos:

* Ver containers rodando:

```bash
docker compose ps
```

ou

```bash
docker ps
```

* Ver todos, até os que estão parados:

```bash
docker compose ps -a
```

> Experimente rodar `docker compose stop` para pausar o container, e depois `docker compose ps -a` para ver ele parado.

---

## 🧪 Teste rápido

Agora que está com tudo rodando, use um gerenciador como **DBeaver**, **TablePlus**, ou mesmo o `psql` via terminal para conectar no banco.
Use:

* Host: `localhost`
* Porta: `5432`
* Usuário: `postgres`
* Senha: `local` (ou a senha que você colocou)

---

## ✨ Conclusão

Pronto! Agora você tem um banco PostgreSQL rodando com Docker de forma simples e leve. Essa configuração é perfeita pra testes locais, projetos pessoais e ambientes de desenvolvimento. Se quiser avançar depois, dá pra adicionar volumes, múltiplos bancos, backup automático e muito mais.

Se curtir esse tipo de conteúdo, deixa uma ⭐ no repositório e bora codar! 🚀