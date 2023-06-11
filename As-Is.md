# Documentação As-Is

O projeto do grupo YJL Stock Monitoring utiliza um estilo arquitetural baseado em Camadas, o estilo Cliente-Servidor.

​Nesse estilo arquitetural, existem 2 camadas principais:

- [Front-end](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/src/app)
- [Back-end](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/backend)

​A comunicação entre essas duas camadas é feita por chamadas HTTP através da internet. Essas chamadas, ou comunicações, são iniciadas pelo cliente. Não existe comunicação entre os clientes.


​A arquitetura do Front-end ficaria dessa forma:

##  Front-end

O diagrama abaixo representa a parte do front-end da plataforma web de monitoramento de investimentos YJL Stock Monitoring:

![MicrosoftTeams-image](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/69c2b7e0-e924-4a81-966b-114add802de9)

Para entender melhor a função de cada uma das pages observe a tabela de responsabilidades abaixo:

| Página | Responsabilidades |
| ------ | ------ |
| [Cadastro](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/Pages/Cadastro.js) | A página de cadastro é responsável por cadastrar um novo usuário no sistema para que ele possa permitir o acesso ao sistema (um token será gerado).|
| [Login](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/Pages/Login.js) | A partir do momento em que o usuário é cadastrado no sistema, será possível realizar o login com e-mail e senha para ter acesso ao sistema (um token será resgatado).|
| [Home](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/Pages/Home.js) | A partir do momento em que o login é validado, o usuário é redirecionado para a página home aonde ele poderá navegar por todo o sistema e executar suas atividades principais. |
| [ListaCarteiras](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/Pages/ListaCarteiras.js) | Página onde será alocado os histórico de todos os ativos escolhidos por um usuário. |
| [NovoAtivo](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/Pages/NovoAtivo.js) | Página onde o usuário poderá adicionar novos ativos(ações). |
| [Quiz](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/Pages/Quiz.js) | Modal utilizado para explicar conceitos básicos de investimento para novos usuários(análise de perfil do investidor).|
| [Relatório](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/Pages/Relatorio.js) | Página responsável por gerar relatório de um ativo específico. |

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo:

| Componentes  | Responsabilidades |
| ------------- |:-------------:|
| [Ativo](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/Ativo.js) | Componente responsável por representar um ativo de investimento. |
| [Carteira](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/Carteira.js) |  Componente responsável por representar uma carteira de investimentos atrelada ao usuário.  |
| [Doghnut](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/Doghnut.js)  |  Componente responsável por representar graficamente o Doghnut "gráfico de setores".   |
| [Dropdown](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/Dropdown.js) |  Componente responsável por representar o Dropdown.  |
| [Graphic](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/Graphic.js) | Componente responsável pela representação gráfica de um determinado ativo.  |
| [Lista Ativos](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/ListaAtivos.js) |  Componente responsável por listar os ativos de investimentos. |
| [Logo](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/Logo.js) |  Componente responsável por representar a logo YJL Stock Monitoring. |
| [Modal](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/Modal.jsx) |  Componente responsável por representar o pop-up do site. |
| [ModalCadastro](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/ModalCadastro.jsx) |  Componente responsável por realizar o pop-up de cadastro. |
| [NavBar](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/NavBar.js) | Componente responsável por representar o menu da aplicação.  |
| [ValuePanel](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/src/app/components/ValuePanel.js) | Componente responsável por representar o painel de valores.  |


## Back-End

O diagrama abaixo representa a parte do back-end da plataforma web de monitoramento de investimentos YJL Stock Monitoring:

![MicrosoftTeams-image (1)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/cdd5ed93-5717-43a9-8ea4-ef92fe5b12ee)

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo:

| Módulo | Responsabilidade |
| ------ | ------ |
| [Server](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/backend/app.js) | Arquivo responsável por inicializar o back-end, se conectar com o banco de dados e integrar as rotas. O app utiliza express.js como framework e mongoDB como banco de dados noSQL.|
| [Routes](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/backend/routes) | Pasta responsável por armazenar as rotas que fazem integração com os controllers para realizar as atividades necessárias. |
| [AtivosController](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/backend/bin) | Módulo responsável por interagir com os arquivos de modelo da aplicação, especificamente, com o Model Ativo com o objetivo de gerenciar os ativos presentes na carteira dos usuários cadastrados no sistema. |
| [UsuariosController](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/backend/bin) | Módulo responsável por interagir com os arquivos de modelo da aplicação, especificamente, com o Model Usuário com o objetivo de cadastrar um novo cliente ao sistema. |
| [Ativo](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/backend/models/ativos.js) | Representa a entidade Ativo no banco de dados. |
| [Usuarios](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/backend/models/ativos.js) | Representa a entidade Usuario no banco de dados. | 

## Diagramas de Comunicação

Os diagramas de comunicação abaixo têm como objetivo mostrar como os objetos interagem para executar o comportamento de um caso de uso específico. Os casos de uso escolhidos nos diagramas abaixo são "Cadastrar um novo usuário" e "Adicionar novo ativo na carteira".

![gilmar01](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/aed08447-9401-4eeb-af5e-b8570b1d76c1)
![gilmar02](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/37e7a474-6ea3-4919-9b14-0a3bf9c668fe)

## Diagrama completo

O diagrama a seguir apresenta a estrutura completa da aplicação. A interação entre o Front-end e o Back-end ocorre por meio de requisições HTTP. Essas requisições são iniciadas pelos componentes localizados dentro das Pages.
![MicrosoftTeams-image (2)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/c56ac433-3ec6-40c5-990f-8b6c42c5b6b0)



