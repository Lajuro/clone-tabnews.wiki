## Introdução

Para fazer a configuração de uma imagem PostgreSQLe subir via Docker compose no seu projeto, basta criar um arquivo `compose.yaml` no seu projeto, existe uma prática que é criar uma pasta com o nome de "infra", pois aqui iremos subir um container de uma imagem Alpine, na versão 3.18, que existe dentro da versão 16.0 da imagem Docker do PostgreSQL.

## Docker Hub

Dentro do Docker Hub, você pode procurar por Postgres e escolher a [postgres](https://hub.docker.com/_/postgres).

### Versão 16.0-alpine3.18

Na página principal, você verá várias versões suportadas, o que também pode ser consultado na aba Tags. Inclusive a versão que iremos utilizar, pode ser encontrado na aba Tags e procurar por 16.0-alpine3.18 no campo de busca.

Essa é a versão que iremos utilizar como imagem para configuração, porém pode ser escolhido outras mais recentes. Essa versão foi usada no curso.dev, porém para os dias de hoje existem versões mais novas. O que importa é ser Alpine, pois ele é uma distribuição Linux que pesa menos de 10MB, pois foi projetada para ocupar a menor quantidade de recursos possível.

## Criando o compose.yaml

Esse arquivo `compose.yaml`, caso ainda não tenha criado ele (pois citei na introdução), ele é um arquivo de configuração de um Docker Compose, antes poderia usar o nome docker-compose.yaml, porém a nova prática se tornou criar um arquivo compose.yaml. Esse arquivo iremos configurar toda a receita de criação dessa máquina, exatamente da forma que queremos, porém a forma base da imagem escolhida já basta, com exceção de que precisaremos ainda criar a única variável de ambiente obrigatória, que é a `POSTGRES_PASSWORD`, e fazer o compartilhamento das portas, expondo a porta original do Postgres que é a 5432.

> [!IMPORTANT]
> Você pode apenas usar espaços para a indentação, sendo proibido o uso de tab. Porém caso estiver usando uma IDE e ela estiver convfigurado para que quando você pressionar tab, ele insere espaços, então o tab vai funcionar nesse caso, pois vai estar colocando espaços no lugar.

Para criar esse arquivo, vamos então primeiro definir qual o serviço que iremos subir, e o nome que iremos definir será "database":
```yaml
services:
  database:
    ...
```

Esse `database` é realmente o nome do serviço, eu poderia dar qualquer nome, como:
```yaml
services:
  um_nome_qualquer:
    ...
```

### Convenção de nomenclatura de variáveis

#### ✅ **Padrão permitido (tecnicamente):**

O Docker Compose **permite** nomes de serviços que sigam as regras básicas de nomes YAML + convenções do Compose. Isso inclui:

* **Letras minúsculas** (`a-z`)
* **Números** (`0-9`)
* **Underline** (`_`)
* **Hífen** (`-`)

Exemplos válidos:

```yaml
services:
  database:
  my_database:
  my-database:
  database2:
```

---

#### ⚠️ **Boas práticas recomendadas:**

Apesar de o Compose permitir alguns caracteres extras, seguir boas práticas evita problemas e mantém o projeto mais limpo.

##### ✔️ Recomenda-se:

* **Letras minúsculas**
* **Palavras separadas por hífen ou underline**, com preferência por **hífen** (`-`) em ambientes mais Unix-like
* Nomes **curtos e descritivos**
* Evitar nomes genéricos como `app`, `web` (a não ser que tenha clareza no contexto)

Exemplo ideal:

```yaml
services:
  postgres-db:
  redis-cache:
  api-server:
```

---

#### ❌ Evite:

* **Espaços** (não são permitidos)
* **Caracteres especiais** como `@`, `#`, `*`, etc.
* **Letras maiúsculas** (funciona, mas pode causar confusão e não é uma boa prática)

Exemplo inválido:

```yaml
services:
  Meu_Service:  # ❌ ruim por usar maiúsculas e mistura de idiomas
  backend@api:  # ❌ caracteres especiais inválidos
```

###  Definindo a imagem

Agora vamos adicionar a versão alpine, que é uma versão extremamente leve na versão "postgres:16.0-alpine3.18", que pegamos lá no [Docker Hub do postgres](https://hub.docker.com/_/postgres):

```yaml
services:
  database:
    image: "postgres:16.0-alpine3.18"
```
> Ai nesse caso, claro, você vai usar a versão que você desejar.

> [!TIP]
> Se tentarmos rodar agora com `docker compose up`, receberemos um erro de que falta configurar a variável obrigatória que é a `POSTGRES_PASSWORD`.

### Definindo as variáveis de ambiente

Basta fazermos a adição, abaixo do parâmetro `image`, o parâmetro `environment` e iremos adicionar a variável obrigatória `POSTGRES_PASSWORD`:

```yaml
services:
  database:
    image: "postgres:16.0-alpine3.18"
    environment:
      POSTGRES_PASSWORD: "local"
```
> A senha do Postgres aqui foi definida como `local`, então quando formos acessar o banco de dados Postgres, teremos que informar a senha que foi definido aqui, então coloque a senha que quiser.

### Finalizando com a exposição da porta do Postgres

Agora, para finalizar a configuração, basta que a gente defina que deverá expor a porta 5432 vinda do container para fora desse container. Assim, essa porta poderá ser usado na máquina atual como se estivesse rodando na sua máquina, e não na máquina virtual. A porta 5432, é padrão do Postgres, observe que não configuramos nenhuma porta em lugar nenhum. O padrão de definição da porta é `<máquina>:<container>`, onde o número do `<container>` vai ter que ser obrigatoriamente 5432, porque é lá que está o Postgres, já o valor que pode ser passado em `<máquina>` é qualquer um que você quiser, porém se passar também 5432, vai ser até mais fácil consumir o Postgres desse container, pois por padrão já vai procurar por essa porta 5432.

```yaml
services:
  database:
    image: "postgres:16.0-alpine3.18"
    environment:
      POSTGRES_PASSWORD: "local"
    ports:
      - "5432:5432"
```
> Observe que o valor de ports é preciso ser passado com esse hífen, pois podemos expor uma ou mais portas, se tivesse mais uma linha com `- "8080:8080"`, significa que iria expor essa porta também.

> [!TIP]
> Você pode definir o valor da porta em string ou em number, você quem escolhe. Ou seja, funcionaria também como `- 5432:5432`.

## Rodando a aplicação

Agora que você está com tudo configurado, então vamos executar esse arquivo compose.yaml, para isso basta rodarmos o seguinte comando:

```bash
docker compose -f infra/compose.yaml up -d
```

> **Explicando o comando**<br>
> `docker compose`: serve para iniciar o docker compose, porém sem os outros parâmetros, é apenas um comando para explicar o que pode ser feito com ele, quais são os parâmetros disponíveis e qual ação cada parâmetro irá fazer.<br>
> `-f <path_do_arquivo_compose.yaml>`: caso você não estiver no diretório onde está o arquivo compose.yaml, então você terá que passar o path.<br>
> `up`: diz que iremos criar ou iniciar o container<br>
> `-d ou --detach`: essa flag serve para podermos liberar (detach) o terminal, pois sem ele o terminal fica travado com o log do container rodando.

E com isso, deverá subir com sucesso.

### Desligando o container

Para que você desligue o container desses serviços, você deve escrever o seguinte comando:

```bash
docker compose -f infra/compose.yaml down
```
> Igual o `up`, porém para e remove os containers e networks.

### Ver os containers que existem

Para ver os containers que estão rodando, você pode rodar `docker compose ps` ou `docker ps`, porém atenção, tem que estar rodando.

Para ver os que estão com o estado de para, adicione a flag `-a` ou `--all`, que vai trazer até os que estiverem parados.

> Para simular um que esteja parado, você pode primeiro subir com o `docker compose up`, depois rodar `docker compose stop` para parar o container mas não excluir, e então rodar `docker composer ps` e verá que não mostra nada, porém se executar `docker composer ps -a`, você verá até o container com o status de parado.
