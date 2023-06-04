### _Levantamento de arquitetura as-is:_
- Não possui nenhuma arquitetura específica.
- Divisão entre componentes em páginas.
- Possui uma semi-integração/criação de rotas utilizando Redux.
- Dependências expostas.(Não seguro)
- Possui algumas rotas desnecessárias.(/cadastro/questionario)??
- Senhas estão encriptadas.(Cryptos)

***


### _Sugestão de arquitetura to-be:_
- Implementar arquitetura de sistema REST; estilo arquitetural client-server.
- Separar o arquivo de api e ui.

***

### _Devem incluir os padrões e estilos arquiteturais utilizados/a serem utilizados:_
- Implementação do Command no sistema de cadastro(LoginC.js/CadastroC.js) do sistema.
- Implementação do Observer no controle do fetch.
- Implementação do Mediator no controle dos campos de input do sistema.
- Implementação do Bridge para setar o token dependendo do tipo de investidor.


***


### _Sugestões de uso de táticas para melhorar a Performance e Segurança da aplicação:_
- Esconder as dependências do yarn no .gitignore.
- Criar middleware para verificar e validar acesso a rota necessária.
- Utilizar um padrão de segurança.
- Fazer a validação das informações importadas no cadastro.