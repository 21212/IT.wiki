O gitosis é um componente que facilita a gerência de acesso aos seus projetos GIT.

## Instalação

`sudo yum install gitosis`

Renomear o usuário de 'gitosis' para 'git' (para usar urls da forma: git@git.suaempresa.com:projeto.git):

`sudo usermod -l git gitosis`

## Inicialização

Primeira chave pública do repositório:

`sudo -H -u git gitosis-init < /tmp/id_rsa.pub`
`>> Initialized empty Git repository in /var/lib/gitosis/repositories/gitosis-admin.git/`
`>> Reinitialized existing Git repository in /var/lib/gitosis/repositories/gitosis-admin.git/`

## Adicionando usuários

## Adicionando projetos
