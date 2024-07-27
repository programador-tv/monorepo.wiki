
# primeiros passos

Se você tem o projeto clonado e consegue executar os principais sistemas.

Instale a ferramente `csharpier` globalmente

`dotnet tool install -g csharpier`

antes de realizar commit execute na raiz do repositório

`dotnet csharpier .`

Isso deixará o código com a formatação adequada.

---

## branchs
Usamos o seguinte padrão para os nomes de branchs
> [inicial primeiro nome][inicial ultimo nome]-[feature/hotfix/refactor]-[descricaoResumidaCamelCase]

> exemplo: ew-hotfix-corrigeTextoBotaoLogin

## commits

Não somos rigorosos em relação a descrição dos commits, inclusive não é mal visto a mistura de inglês com português de vez em quando, de qualquer forma focamos no inglês para treinar mais habilidades ;)

## pull requests

Quando tiver commitado seu código você deve criar um novo pull request para a branch `main`, essa etapa existe para garantir que:
- Seu código atende nossos padrões de qualidade
- Seu código não quebra outras funcionalidades
- Seu código atende ao que foi proposto pela tarefa

Sendo assim, antes de compartilhar o link do seu pull-request você deve observar a analise que o sonar cloud realiza de seu código, sendo uma etapa de revisão inteligente reduzindo o esforço humano, observando questões de segurança e boas práticas

![image](https://github.com/user-attachments/assets/99e41219-7fa9-40eb-8cc4-f1ff89061a5c)


---

Uma vez que tenha garantido que seu código atende as nossas etapas de validação automática você pode compartilhar o link do seu pull request no canal **revisao-pull-requests** no discord


outros menbros do time irão revisar visualmente seu código e eventualmente rodar sua branch localmente para garantir que está tudo certo, quando isso for feito irão aprovar suas alterações

![image](https://github.com/user-attachments/assets/76e8b1f0-b419-416c-9155-3ba4390ea493)


Quando isso acontecer você pode mergear seu pull-request

![image](https://github.com/user-attachments/assets/f945ddb6-5184-4df6-86cd-4c9612dfde9f)


## produção

Quando isso acontecer seu código ficará na fila de subida.

Por motivos de segurança esse processo não é automatizado e depende de uma ação do Eduardo, que a realiza algumas vezes por dia ou sob demanda.

Ele informará quando as alterações estiverem no ar e você poderá validar sua alteração simulando um usuário comum e garantindo que tudo está como deveria

## partiu próxima?

Sim, porém antes de ir para outra tarefa
- verifique se alguém do seu time está com pull request aberto aguardando revisão
- verifique se alguém do seu time está travado ou precisando de apoio



## Obrigado por ler

Sugestões de melhoria para esse documento ou duvidas podem ser tratadas no canal de duvidas no discord

