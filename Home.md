## Bem-vindo a documentação do smart-cleaner-ui!

Aqui está contido a descrição das principais funcionalidades e uma descrição detalhada da arquitetura e recursos utilizados no processo de desenvolvimento.


**Link para acesso do projeto**

Para acessar o projeto em produção visite: http://production.eba-32pvrax3.us-east-1.elasticbeanstalk.com/

### 1. Como rodar o projeto
Para mais informações sobre como rodar o projeto você deve acessar os README no repositório de cada um dos respectivos projetos.

[- SmartCleaner API - Gin Gonic](https://github.com/rafaelsouzak2b/smart-cleaner-api/) <br><br>
[- SmartCleaner UI - NextJS](https://github.com/rafaelsouzak2b/smart-cleaner-ui/)

<br>

### 2. Arquitetura de infraestrutura 
O projeto utiliza NextJs no Frontend e GO com o Framework Gin Gonic no backend. O deploy da aplicação está sendo feito na AWS utilizando uma instância do tipo ECS (Docker). O banco de dados utilizados é o Postgres. E as pipelines estão sendo gerenciadas pelo Github Actions.

<p align="center">
<img width="695" alt="Screenshot 2024-06-29 at 10 24 53 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/302b874f-e169-449f-a677-e0f7f9d06172">
</p>

### 3. Interface do produto

### 4. Pipeline
A pipeline executa o processo de build e instação das dependências da aplicação, em seguida executa os testes unitários e por fim faz o deploy na AWS.
Os testes unitários estão sendo executados em nossa pipeline no Github Actions. Para saber mais como rodar os testes em ambiente de desenvolvimento acesso os links no tópico 1 desta documentação.

<p align="center">
<img width="1033" alt="Screenshot 2024-06-29 at 10 44 39 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/e995b803-c971-4cc8-8e34-0a43c53ac3cd">
</p>

### 5. Telemetria e logs.
O monitoramento de erros e exceções está sendo realizado pela ferramenta Sentry que possui pacotes de integração com diversas linguagens e frameworks.

<img width="1428" alt="Screenshot 2024-06-29 at 10 50 52 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/cd9d64dd-2432-4e98-9d2c-3393b8cf9df5">

### 6. Artefatos do produto


