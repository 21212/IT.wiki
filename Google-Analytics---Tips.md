1) Quando vc roda a sua aplicação localmente (durante desenvolvimento) ela gera views no Google Analytics. Para evitar isso, aqui vai a solução:
http://stackoverflow.com/questions/7923828/what-happens-to-google-analytics-when-i-run-the-page-locally

Resumo Prático: adicione em cada página o código abaixo, substituindo "www.easyaula.com.br" pelo domínio da sua empresa.
_gaq.push(['_setDomainName', 'www.easyaula.com.br']);
Esse código faz com que o Google só registre os acessos provenientes de www.easyaula.com.br, e não de, por exemplo, localhost.

-------------------

2) Para evitar que os acessos da sua máquina (e/ou da sua equipe) afetem as pageviews do google analytics do site em produção, aqui vai a solução:
(Isso faz sentido qdo vc ainda tem muito pouco tráfego e os acessos da sua equipe podem ser considerados relevantes)
http://fritteritter.hubpages.com/hub/Google-Analytics-Easy-Exclude-Traffic-Filtering

Resumo prático: 
2.1) executar um javascript localmente que faz com que o Google adicione um cookie no seu browser com um identificador da sua máquina (vc escolhe o identificador, por exemplo "Mac Diego")
2.2) criar um filtro no Google analytics que exclui as pageviews que possuem determinados identificadores (no caso, os da sua máquina, e/ou das máquinas da sua equipe).

-------------------

3) Como debugar o código do Google Analytics? Veja no link abaixo alguns dos motivos pelo qual você gostaria de debugar isso e como fazer.
http://analytics.blogspot.com.br/2010/08/new-tools-to-debug-your-tracking-code.html

Resumo prático:
Adicione um arquivo chamado ga_debug.js em cada página que contém o seu tracking code OU utilize o plugin do Google Chrome "Tracking Code Debugger"
