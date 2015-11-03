Esta página reúne qualquer correção que não se enquadre noutro assunto.

# UCK não retoma o build

O UCK dá erro ao iniciar se houver algum repositório inválido adicionado à _sourceslist_ da Live CD parcialmente pronta. Para resolver isso foi necessário observar o log (arquivo `build.log` na pasta `tmp` do HOME do usuário), para e modificar a ordem de customização da distribuição de maneira que o Terminal surja antes de acontecer o `apt-get update` (induzido pelo UCK). Assim, a _sourceslist_ pôde deixar de ter os repositórios problemáticos, e somente dessa forma a customização pôde ser continuada. 

- Tutorial de referência: "[apt-get error=100](https://answers.launchpad.net/uck/+question/140547)", uma questão no Launchpad do UCK