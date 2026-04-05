#  Biblioteca API

API REST para gerenciamento de biblioteca desenvolvida com Spring Boot e hospedada na Azure.

## Grupo
- Lucas Chicote - RM: 559366
- Lucas Gomes - RM: 559607
- Henrique - RM: 560698

## Tecnologias
- Java 17
- Spring Boot 3.2.0
- Spring Data JPA / Hibernate
- SQL Server (Azure PaaS)
- Azure App Service
- Azure Application Insights

---
# How To - Deploy da Aplicação Biblioteca API no Azure

## 1. Clonar o Repositório
```bash
git clone https://github.com/SEU_USUARIO/biblioteca-api.git
cd biblioteca-api
```
 
---
 
## 2. Criar os Recursos na Azure
 
### 2.1 - Criar Resource Group
```bash
az group create --name rg-biblioteca --location eastus
```
 
### 2.2 - Criar SQL Server
```bash
az sql server create \
  --name sql-biblioteca \
  --resource-group rg-biblioteca \
  --location eastus \
  --admin-user adminbiblioteca \
  --admin-password Biblioteca@2026
```
### 2.4 - Criar o Banco de Dados
```bash
az sql db create \
  --resource-group rg-biblioteca \
  --server sql-biblioteca \
  --name db-biblioteca \
  --service-objective Basic
```
 
### 2.5 - Criar App Service Plan
```bash
az appservice plan create \
  --name plan-biblioteca \
  --resource-group rg-biblioteca \
  --sku B1 \
  --is-linux
```
 
### 2.6 - Criar Web App (Java 17)
```bash
az webapp create \
  --resource-group rg-biblioteca \
  --plan plan-biblioteca \
  --name biblioteca-api-app \
  --runtime "JAVA:17-java17"
```
 
### 2.7 - Criar Application Insights
```bash
az monitor app-insights component create \
  --app insights-biblioteca \
  --location eastus \
  --resource-group rg-biblioteca
```
 
### 2.8 - Configurar variável do Application Insights no Web App
```bash
az webapp config appsettings set \
  --resource-group rg-biblioteca \
  --name biblioteca-api-app \
  --settings APPINSIGHTS_INSTRUMENTATIONKEY="SUA_CHAVE_AQUI"
```
 
---
 
## 3. Build da Aplicação
```bash
mvn clean package -DskipTests
```
 
---
 
## 4. Deploy para o Azure
```bash
az webapp deploy \
  --resource-group rg-biblioteca \
  --name biblioteca-api-app \
  --src-path target/biblioteca-api-1.0.0.jar \
  --type jar
```
 
---

## 6. Testar a Aplicação
 
### Health Check
```
GET https://biblioteca-api-app.azurewebsites.net/actuator/health
```
 
### Listar Livros
```
GET https://biblioteca-api-app.azurewebsites.net/api/livros
```
 
---

## Endpoints da API

### Livros
| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | /api/livros | Lista todos os livros |
| GET | /api/livros/{id} | Busca livro por ID |
| POST | /api/livros | Cria novo livro |
| PUT | /api/livros/{id} | Atualiza livro |
| DELETE | /api/livros/{id} | Remove livro |

### Empréstimos
| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | /api/emprestimos | Lista todos |
| GET | /api/emprestimos/{id} | Busca por ID |
| GET | /api/emprestimos/pendentes | Lista pendentes |
| POST | /api/emprestimos | Cria empréstimo |
| PUT | /api/emprestimos/{id}/devolver | Devolve livro |
