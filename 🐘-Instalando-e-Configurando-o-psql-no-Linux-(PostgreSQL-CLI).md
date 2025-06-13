<html>
<body>
<!--StartFragment--><html><head></head><body><p>Claro, Roberto! Aqui está o artigo completo com a <strong>formatação corrigida</strong>, especialmente na parte da tabela de erros, e com o Markdown todo pronto pra colar no Wiki sem bugs:</p>
<hr>
<h1>🐘 Instalando e Configurando o <code inline="">psql</code> no Linux (PostgreSQL CLI)</h1>
<p>Se você quer acessar o PostgreSQL direto pelo terminal, o comando mágico é o <code inline="">psql</code>. Esse é o <strong>cliente de linha de comando oficial</strong> do Postgres e te permite conectar, criar tabelas, executar queries e muito mais.</p>
<p>Este guia vai te mostrar <strong>como instalar, configurar e começar a usar o <code inline="">psql</code> no Linux</strong>, passo a passo.</p>
<hr>
<h2>🧰 O que é o <code inline="">psql</code>?</h2>
<p><code inline="">psql</code> é uma ferramenta que permite interagir com bancos PostgreSQL diretamente pelo terminal.</p>
<p>Com ele, você pode:</p>
<ul>
<li>
<p>Acessar um banco local ou remoto</p>
</li>
<li>
<p>Executar comandos SQL (SELECT, INSERT, etc.)</p>
</li>
<li>
<p>Gerenciar usuários, permissões e bancos</p>
</li>
<li>
<p>Fazer queries rapidinho sem precisar de interface gráfica</p>
</li>
</ul>
<hr>
<h2>🐧 Instalando no Linux</h2>
<h3>📦 Para distribuições baseadas no <strong>Debian/Ubuntu</strong>:</h3>
<pre><code class="language-bash">sudo apt update
sudo apt install postgresql-client -y
</code></pre>
<blockquote>
<p>Isso vai instalar apenas o cliente, <strong>sem o servidor</strong> (ideal se você só quer se conectar a um banco externo ou container).</p>
</blockquote>
<hr>
<h3>📦 Para distribuições baseadas no <strong>Arch (Manjaro, EndeavourOS, etc.)</strong>:</h3>
<pre><code class="language-bash">sudo pacman -S postgresql
</code></pre>
<hr>
<h3>📦 Para distribuições baseadas no <strong>Fedora/RHEL/CentOS</strong>:</h3>
<pre><code class="language-bash">sudo dnf install postgresql
</code></pre>
<hr>
<h2>🤔 Como saber se funcionou?</h2>
<p>Depois da instalação, você pode verificar se o <code inline="">psql</code> está disponível com:</p>
<pre><code class="language-bash">psql --version
</code></pre>
<p>Se aparecer algo como <code inline="">psql (PostgreSQL) 16.0</code>, então deu tudo certo!</p>
<hr>
<h2>🔌 Conectando ao PostgreSQL</h2>
<p>Se você está rodando um container com PostgreSQL (como configuramos anteriormente com Docker), a forma mais comum de conectar é:</p>
<pre><code class="language-bash">psql -h localhost -p 5432 -U postgres
</code></pre>
<p>Explicando os parâmetros:</p>
<ul>
<li>
<p><code inline="">-h</code>: o host (localhost, no caso)</p>
</li>
<li>
<p><code inline="">-p</code>: a porta (5432, padrão do Postgres)</p>
</li>
<li>
<p><code inline="">-U</code>: o nome do usuário (geralmente <code inline="">postgres</code>)</p>
</li>
</ul>
<p>Ele vai pedir a senha, que você definiu no <code inline="">POSTGRES_PASSWORD</code> do <code inline="">compose.yaml</code>.</p>
<hr>
<h2>💡 Dica: usando variável de ambiente para a senha</h2>
<p>Se quiser automatizar o login e evitar digitar a senha toda vez, você pode usar a variável <code inline="">PGPASSWORD</code> assim:</p>
<pre><code class="language-bash">PGPASSWORD=local psql -h localhost -p 5432 -U postgres
</code></pre>
<blockquote>
<p>📌 Substitua <code inline="">"local"</code> pela senha que você definiu no Docker.</p>
</blockquote>
<hr>
<h2>✍️ Exemplos de uso</h2>
<p>Com o <code inline="">psql</code> aberto, você pode executar comandos SQL, como:</p>
<pre><code class="language-sql">CREATE DATABASE teste;
\c teste -- conecta na base teste
CREATE TABLE usuarios (
  id SERIAL PRIMARY KEY,
  nome TEXT NOT NULL
);
INSERT INTO usuarios (nome) VALUES ('Roberto');
SELECT * FROM usuarios;
</code></pre>
<hr>
<h2>🚪 Saindo do psql</h2>
<p>Para sair do terminal interativo do <code inline="">psql</code>, digite:</p>
<pre><code class="language-bash">\q
</code></pre>
<hr>
<h2>🛠 Erros comuns e como resolver</h2>

Erro | Possível solução
-- | --
psql: command not found | O psql não está instalado ou não está no PATH. Instale com os comandos acima.
FATAL: password authentication failed | Verifique se a senha passada com PGPASSWORD está correta.
could not connect to server: Connection refused | O container Postgres pode não estar rodando. Use docker ps para checar.


<hr>
<h2>🧪 Teste rápido com Docker</h2>
<p>Se você configurou seu PostgreSQL com Docker (como no guia anterior), rode o comando abaixo no terminal e veja se conecta:</p>
<pre><code class="language-bash">PGPASSWORD=local psql -h localhost -p 5432 -U postgres
</code></pre>
<p>Se abrir o terminal do <code inline="">psql</code>, deu certo! 🙌</p>
<hr>
<p>Se quiser, posso te ajudar a transformar esse conteúdo em uma versão com links navegáveis no próprio Wiki ou montar uma estrutura com índice de tópicos. Só avisar!</p></body></html><!--EndFragment-->
</body>
</html>