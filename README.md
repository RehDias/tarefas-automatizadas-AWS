#  Automação de Tarefas com AWS Lambda, S3 e DynamoDB (Localstack)

Projeto desenvolvido durante o bootcamp **Santander Code Girls - 2025**, em parceria com a **DIO**, com foco em **tarefas automatizadas utilizando serviços AWS localmente**.
A proposta foi **simular um ambiente AWS completo** usando **Localstack**, criando uma automação onde o upload de um arquivo em um bucket **S3** dispara uma **Lambda Function** que processa os dados e os salva em uma tabela **DynamoDB**, além de integrar uma **API Gateway** para consultas.

---

##  Conceitos e Anotações Importantes

* **AWS Lambda**: serviço que executa código sob demanda sem necessidade de servidor.
* **Amazon S3**: armazenamento de objetos, usado para armazenar arquivos e disparar eventos.
* **DynamoDB**: banco NoSQL da AWS, utilizado para persistir dados processados.
* **API Gateway**: responsável por expor endpoints HTTP/REST para interagir com a Lambda.
* **Localstack**: ferramenta que permite simular localmente os serviços AWS via Docker.
* **Automação do fluxo:**
  Upload → Trigger no S3 → Invoca Lambda → Processa JSON → Grava no DynamoDB → Consulta via API.

---

##  Pré-requisitos

* **Python 3.9+**
* **Docker** instalado e em execução
* **AWS CLI** configurado
* **Localstack** instalado (via CLI ou Docker)

### Instalar e validar o Localstack

```bash
pip install localstack
localstack --version
```

### Executar o Localstack (via Docker)

```bash
docker run -d --name localstack -p 4566:4566 -p 4571:4571 \
  -e SERVICES=ALL -e DEBUG=1 \
  -v /var/run/docker.sock:/var/run/docker.sock localstack/localstack
```

---

##  Configuração do Ambiente AWS Local

### 1️ Configurar credenciais locais (PowerShell ou terminal)

```bash
aws configure
```

```bash
$env:AWS_ACCESS_KEY_ID="test"
$env:AWS_SECRET_ACCESS_KEY="test"
$env:AWS_DEFAULT_REGION="us-east-1"
$env:AWS_DEFAULT_OUTPUT="json"
```

*(As credenciais podem ser fictícias — Localstack não as valida.)*

---

##  Criação dos Recursos

### 2️ Criar bucket S3

```bash
awslocal s3api create-bucket --bucket notas-fiscais-upload
```

### 3️ Criar tabela DynamoDB

```bash
awslocal dynamodb create-table \
  --table-name NotasFiscais \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

---

##  Criar e Configurar a Função Lambda

### 4️ Empacotar e criar a função Lambda

Crie um arquivo `lambda_function.py` com o seguinte conteúdo simplificado:

```python
import json
import boto3

def lambda_handler(event, context):
    dynamodb = boto3.resource('dynamodb', endpoint_url='http://localhost:4566')
    table = dynamodb.Table('NotasFiscais')

    for record in event['Records']:
        data = json.loads(record['body'])
        table.put_item(Item=data)

    return {"statusCode": 200, "body": "Nota processada com sucesso"}
```

Compacte o arquivo:

```bash
zip lambda_function.zip lambda_function.py
```

Crie a função Lambda:

```bash
aws lambda create-function \
  --function-name ProcessarNotasFiscais \
  --runtime python3.9 \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://lambda_function.zip \
  --endpoint-url=http://localhost:4566
```

---

##  Conectar o S3 à Lambda

### 5️ Conceder permissão

```bash
aws lambda add-permission \
  --function-name ProcessarNotasFiscais \
  --statement-id s3-trigger-permission \
  --action "lambda:InvokeFunction" \
  --principal s3.amazonaws.com \
  --source-arn "arn:aws:s3:::notas-fiscais-upload" \
  --endpoint-url=http://localhost:4566
```

### 6️ Criar notificação de evento no bucket

Crie um arquivo `notification.json` com o conteúdo:

```json
{
  "LambdaFunctionConfigurations": [
    {
      "LambdaFunctionArn": "arn:aws:lambda:us-east-1:000000000000:function:ProcessarNotasFiscais",
      "Events": ["s3:ObjectCreated:*"]
    }
  ]
}
```

Aplique a configuração:

```bash
aws s3api put-bucket-notification-configuration \
  --bucket notas-fiscais-upload \
  --notification-configuration file://notification.json \
  --endpoint-url=http://localhost:4566
```

---

##  Testando a Automação

### 7️ Gerar arquivo para upload

Crie um arquivo `notas_fiscais.json`:

```json
{"id": "NF-001", "cliente": "João Silva", "valor": 500.0, "data_emissao": "2025-01-31"}
```

Envie para o S3:

```bash
aws s3 cp notas_fiscais.json s3://notas-fiscais-upload --endpoint-url=http://localhost:4566
```

Verifique se os dados foram gravados no DynamoDB:

```bash
aws dynamodb scan --table-name NotasFiscais --endpoint-url=http://localhost:4566
```

---

##  Integração com API Gateway (opcional)

Crie uma API para acessar as notas:

```bash
aws apigateway create-rest-api --name "NotasFiscaisAPI" --endpoint-url=http://localhost:4566
```

Conecte os métodos (POST/GET) à Lambda.

---

##  Conclusão e Insights

* O **Localstack** é excelente para testar serviços AWS localmente, sem custos.
* A **Lambda Function** é acionada automaticamente ao detectar o upload no **S3**.
* O **DynamoDB** armazena as informações processadas sem precisar de um servidor ativo.
* Esse fluxo mostra a **integração entre múltiplos serviços AWS** em um ambiente local.
* É uma ótima forma de praticar **Serverless e automação de tarefas em cloud**.

---

##  Tecnologias Utilizadas

* AWS Lambda
* Amazon S3
* DynamoDB
* API Gateway
* Localstack
* AWS CLI
* Python 3.9
