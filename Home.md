# Bem-vindo a documentação do smart-cleaner-ui!

Aqui está contido a descrição das principais funcionalidades e uma descrição detalhada da arquitetura e recursos utilizados no processo de desenvolvimento.


**Link para acesso do projeto**

Para acessar o projeto em produção visite: <a href="http://production.eba-32pvrax3.us-east-1.elasticbeanstalk.com/" target="_blank">SmartCleaner</a>



## 1. Como rodar o projeto
Para mais informações sobre como rodar o projeto você deve acessar os README no repositório de cada um dos respectivos projetos.

 <a href="https://github.com/rafaelsouzak2b/smart-cleaner-api/" target="_blank">- SmartCleaner API - Gin Gonic</a>
 <br><br>
 <a href="https://github.com/rafaelsouzak2b/smart-cleaner-ui/" target="_blank">- SmartCleaner UI - NextJS</a>

<br>

## 2. Arquitetura de infraestrutura 
O projeto utiliza NextJs no Frontend e GO com o Framework Gin Gonic no backend. O deploy da aplicação está sendo feito na AWS utilizando uma instância do tipo ECS (Docker). O banco de dados utilizados é o Postgres. E as pipelines estão sendo gerenciadas pelo Github Actions.

<p align="center">
<img width="695" alt="Screenshot 2024-06-29 at 10 24 53 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/302b874f-e169-449f-a677-e0f7f9d06172">
</p>

## 3. Interface do produto
O produto conta com diferentes telas que serão destacadas abaixo.

### 3.1. Tela inicial
<p align="center">
<img width="1364" alt="Screenshot 2024-06-29 at 11 49 02 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/3dff65e2-993e-4001-865c-a24448eb421d">
</p>

### 3.2. Contratar profissionais
<p align="center">
<img width="1350" alt="Screenshot 2024-06-29 at 11 50 28 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/bc520576-94f2-419e-b853-10714dced571">
</p>

### 3.3. Cadastro de novo profissional
<p align="center">
<img width="1269" alt="Screenshot 2024-06-29 at 11 51 51 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/1855f442-a63a-42a9-a613-37967b65e887">
</p>

### 3.4 Tela de login
<p align="center">
<img width="1251" alt="Screenshot 2024-06-29 at 11 53 15 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/fc677097-5dbf-4c14-9b11-196dd62d66dd">
</p>

### 3.5 Perfil de usuário
<p align="center">
<img width="1330" alt="Screenshot 2024-06-29 at 11 55 04 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/67d599b0-97ed-4d35-aa5a-5ea8af1f0665">
</p>


## 4. Pipeline
A pipeline executa o processo de build e instação das dependências da aplicação, em seguida executa os testes unitários e por fim faz o deploy na AWS.
Os testes unitários estão sendo executados em nossa pipeline no Github Actions. Para saber mais como rodar os testes em ambiente de desenvolvimento acesso os links no tópico 1 desta documentação.

<p align="center">
<img width="1033" alt="Screenshot 2024-06-29 at 10 44 39 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/e995b803-c971-4cc8-8e34-0a43c53ac3cd">
</p>

## 5. Telemetria e logs.
O monitoramento de erros e exceções está sendo realizado pela ferramenta Sentry que possui pacotes de integração com diversas linguagens e frameworks.

<img width="1428" alt="Screenshot 2024-06-29 at 10 50 52 AM" src="https://github.com/rafaelsouzak2b/smart-cleaner-ui/assets/9921030/cd9d64dd-2432-4e98-9d2c-3393b8cf9df5">

## 6. Artefatos do produto

Os artefatos gerados durante o desenvolvimento do produto serão listados abaixo.

[- Histórias do usuário](https://github.com/rafaelsouzak2b/smart-cleaner-ui/blob/main/Agendamento%20de%20servi%C3%A7o.pdf){:target="_blank"}
 <br>
[- Diagramas do modelo C4](https://github.com/rafaelsouzak2b/smart-cleaner-ui/blob/main/Diagrama.pdf){:target="_blank"}
 <br>
[- Wireframe](https://github.com/rafaelsouzak2b/smart-cleaner-ui/blob/main/SmartCleaner.pdf){:target="_blank"}
 <br>
