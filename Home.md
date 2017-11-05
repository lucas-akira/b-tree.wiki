# Tutorial - Como contribuir para um projeto no GitHub

## Windows
1. Instale o GitHub Desktop: https://desktop.github.com/
1. Faça login na sua conta GitHub 
1. Selecione opção "Clone a repository"
1. Na Aba URL: Colocar no primeiro campo o link do repositório que você quer adicionar - Ex: https://github.com/lucas-akira/b-tree.git
1. Ainda na Aba URL: No segundo campo selecione onde você quer salvar o projeto
1. Mude a Branch para "_develop_", esta é a que será utilizada para as alterações
1. Se você for um colaborador do projeto, está liberado para alterar, adicionar ou remover arquivos do projeto: fazer a contribuição propriamente dita
    + Qualquer alteração de código e/ou texto será indicado pelo GitHub Desktop
1. Quando estiver satisfeito com as alterações feitas, realizar _commit_ (alteração no projeto remoto):
    + No canto inferior esquerdo do GitHub Desktop, existem dois campos de texto: "_Summary_" e "_Description_"
    + A opção "_Commit to develop_", logo abaixo de _Description_, só estará disponível quando _Summary_ for preenchido
    + _Summary_ é um breve resumo das suas alterações feitas no projeto e é extremamente recomendado ao realizar um _commit_
    + _Description_ é opcional, nele você detalha melhor suas alterações
    + Geralmente o _Summary_ é escrito em inglês e os verbos são utilizados no presente (ex: _Add README.md_ ao invés de _Added README.md_)
    + Clique em "_Commit to develop_" quando estiver satisfeito
1. Agora clique em "_Push origin_" para aplicar suas alterações no repositório remoto

## Linux/Terminal Bash
1. Instale o Git utilizando o gerenciador de pacotes correspondente ao seu Sistema Operacional
    
    Exemplo:

    + `sudo apt-get install git` para Ubuntu/Debian
    + `sudo dnf install git` para Fedora/RHEL

1. Digite `git clone <link do repositório>` para criar uma versão local do repositório no diretório atual (ex: `git clone https://github.com/lucas-akira/b-tree.git`)
1. Feito isso, entre na nova pasta criada com o comando `cd <nome da pasta>`
1. Mude a Branch para "develop" com o comando `git checkout <nome da branch>`, i.e.: `git checkout develop`
1. Verifique a mudança com `git branch`, isso listará todas as branches locais presentes e a selecionada terá um asterisco antes do nome
1. Antes de começar a alterar qualquer coisa, sincronize seu repositório local com o remoto com `git pull`
1. Se você for um colaborador do projeto, está liberado para alterar, adicionar ou remover arquivos do projeto: fazer a contribuição propriamente dita
    + Qualquer alteração de código e/ou texto poderá ser vista com `git diff`
    + Se muitas mudanças forem feitas, a melhor maneira de visualizar as diferenças entre o seu código e o remoto é por algum Ambiente de Desenvolvimento Integrado (IDE) com suporte ao Git
    + Um outro comando muito útil é `git status`, que mostra quais arquivos foram adicionados, modificados ou removidos do repositório local
1. Quando estiver satisfeito com as alterações feitas, realizar _commit_ (alteração no projeto remoto):
    + Adicione os arquivos a serem modificados/adicionados com `git add <caminho até o arquivo alterado>`
    + Use `git add .` para adicionar todos os arquivos alterados (exceto os ignorados)
    + Com todos os arquivos adicionados, aplique `git commit -m "<summary>"`
    + _Summary_ é um breve resumo das suas alterações feitas no projeto e é extremamente recomendado ao realizar um _commit_
    + Geralmente o _Summary_ é escrito em inglês e os verbos são utilizados no presente (ex: _Add README.md_ ao invés de _Added README.md_)
1. Para aplicar de vez suas alterações no remoto, digite `git push`. Será pedido seu usuário e senha do GitHub antes de prosseguir
    + Note que é possível dar vários _commits_ antes de dar um _push_