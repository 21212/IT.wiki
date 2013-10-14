O gitosis é um componente que facilita a gerência de acesso aos seus projetos GIT.

## Instalação

* `sudo useradd git`

Cria o usuário 'git' no seu servidor.

* `sudo su - git`
* `git clone git://github.com/sitaramc/gitolite`
* `mkdir bin`
* `gitolite/install -ln`
* `gitolite setup -pk /tmp/id_rsa.pub`

Onde `/tmp/id_rsa.pub` é a sua chave pública, a primeira a ter privilégios de administração.

## Administrando localmente seu repositório

Saia do servidor e mande, da sua estação de trabalho:

* `git clone git@<endereço do seu servidor>:gitolite-admin.git`

## Adicionando usuários

Copie a chave pública do novo usuário para a pasta `./keydir`

* `git add keydir/<nome_do_usuario>.pub`
* `git push origin master`

## Adicionando projetos

Edite o arquivo `./conf/gitolite.conf`

* Utilize variáveis para agrupar usuários (designers, developers, managers, etc)
* Utilize variáveis para agrupar os projetos
* Utilize variáveis para agrupar grupos (de usuários ou projetos)

```
\#--- USERS ------------------------------------------------------------------
@tech-21212   = tech1 tech2 tech3 \# nome dos arquivos em './keydir' sem extensão '.pub'
@design-21212 = designer1 designer2 designer3
@staff-21212  = @tech-21212 @design-21212

\#--- REPOS ------------------------------------------------------------------
@repo-tools   = tool1 tool2 tool3
@repo-sites   = site1 site2 site3

\#------------------------------------------------------------------- ADMIN --
repo gitolite-admin
  RW+         = @tech-21212 # R = readonly, RW = read-write, RW+ = RW + 'push -f'

\#------------------------------------------------------------------ 21212 ---
repo @repo-tools @repo-sites
  RW+         = @staff-21212
```
