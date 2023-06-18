## Estilo Arquitetural

O projeto do grupo, YJL Stock Monitoring, seguirá utilizando o estilo arquitetural em **Camadas**, como por exemplo, o estilo **Cliente-Servidor**

O projeto continuará sendo divido em duas camadas principias:

- [Front-end](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/src/app)
- [Back-end](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/backend)

## Diagrama To Be

Logo abaixo pode-se visualizar o diagrama da arquitetura To Be:

![MicrosoftTeams-image (1)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/8b685772-f6fe-4461-8b79-d11b29105e5d)

## Back-End

O diagramas abaixo representam a parte do back-end da plataforma web de monitoramento de investimentos YJL Stock Monitoring:

![MicrosoftTeams-image (1)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/cdd5ed93-5717-43a9-8ea4-ef92fe5b12ee)

![MicrosoftTeams-image (2)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/4b1dd9b0-355a-410d-bc53-9140d2b99989)

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo:

| Módulo | Responsabilidade |
| ------ | ------ |
| [Server](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/backend/app.js) | Arquivo responsável por inicializar o back-end, se conectar com o banco de dados e integrar as rotas. O app utiliza express.js como framework e mongoDB como banco de dados noSQL.|
| [Routes](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/backend/routes) | Pasta responsável por armazenar as rotas que fazem integração com os controllers para realizar as atividades necessárias. |
| [AtivosController](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/backend/bin) | Módulo responsável por interagir com os arquivos de modelo da aplicação, especificamente, com o Model Ativo com o objetivo de gerenciar os ativos presentes na carteira dos usuários cadastrados no sistema. |
| [UsuariosController](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/tree/main/backend/bin) | Módulo responsável por interagir com os arquivos de modelo da aplicação, especificamente, com o Model Usuário com o objetivo de cadastrar um novo cliente ao sistema. |
| [Ativo](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/backend/models/ativos.js) | Representa a entidade Ativo no banco de dados. |
| [Usuarios](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/blob/main/backend/models/ativos.js) | Representa a entidade Usuario no banco de dados. | 

## Diagrama de Classe

O diagrama de classe abaixo representa as classes PerfilInvestidor, MaiorRisco e Investidor com a sua respectiva herança:  

![MicrosoftTeams-image (2)](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_7/assets/78915531/ebfd30f2-1a09-4cd6-9195-c0081b1bcdcc)

