Bem vindo à wiki do aplicativo AppCut, vamos guiar você no processo de desenvolvimento e de preparação para executar o aplicativo em sua maquina!

*Um pouco sobre o AppCut:*

Temos como objetivo facilitar e aproximar o usuário de barbearias/salões de beleza. Neste software, o usuário pode ser tanto um indivíduo que procura um cabeleireiro, quanto uma barbearia/salão de beleza que pretende expandir e divulgar seu trabalho, para encontrar mais clientes. O usuário poderá ver os perfis de barbearias, enviar mensagem para ela, agendar o atendimento e realizar o pagamento.

*Para começarmos a produzir o aplicativo temos que preparar nosso ambiente de trabalho:*

# 1- Instalação do VSCode:

O primeiro passo é instalar o editor de código que usaremos para programar o aplicativo, sendo o VSCode o escolhido para o projeto.

Um rápido tutorial para baixar e instalar a ferramenta: https://www.youtube.com/watch?v=_R6YslWRUFk

**Link para download:** https://code.visualstudio.com/download

# 2-Instalar o Ruby e o Ruby on Rails:
Primeiro vamos começar instalando algumas dependências do Ruby On Rails.
## Ubuntu
**1 – Para garantir que temos o necessário para dar suporte ao Webpacker (que é dependência do Ruby On Rails) nós vamos instalar o Yarn e o NodeJs, rode no seu terminal (do ubuntu que você instalou):**

`sudo apt install curl`
`curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -`
`curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -`
`echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list`
`​`
`sudo apt-get update`
`sudo apt-get install git-core zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev nodejs yarn`

**2 – Agora vamos instalar o RVM (gerenciador de versões do Ruby), rode:**

`sudo apt-get install libgdbm-dev libncurses5-dev automake libtool bison libffi-dev`
`gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB`
`curl -sSL https://get.rvm.io | bash -s stable`
`source ~/.rvm/scripts/rvm`
`rvm install 3.0.1`
`rvm use 3.1.1 --default`
`ruby -v`

**3 – Agora instale o bundle rodando:**

`gem install bundler`

Ao executar o passo de instalação do Ruby on Rails digite: `gem install rails -v 6.1.5` pois esta é a versão que utilizaremos.

# 3- Como iniciar um projeto:
