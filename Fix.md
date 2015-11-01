Esta página reúne qualquer correção que não se enquadre noutro assunto.

# UCK não retoma o build

O UCK dá erro ao iniciar se tiver algum repositório inválido adicionado na sources list de uma livecd parcialmente pronta. Para isso, foi necessário modificar observar o log (build.log em tmp dentro de home) para e modificar a ordem de customização da distribuição de maneira que o terminal surgisse antes de rolar o apt-get update, dessa forma, editei a sourceslist e retireri os repositórios problemáticos, antes de continuar a customização. Segue o  tutorial:
   https://answers.launchpad.net/uck/ question/140547