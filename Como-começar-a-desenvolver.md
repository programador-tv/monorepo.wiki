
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
