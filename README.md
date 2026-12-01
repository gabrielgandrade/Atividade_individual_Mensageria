# Atividade Individual 2: Mensageria (Amazon SQS / ElasticMQ)

Implementação de comunicação assíncrona baseada em fila compatível com Amazon SQS para geração de guias de transporte do **Rota Vital**, utilizando o **Caminho A (ElasticMQ local via Docker)**.

## Pré-requisitos
- Docker Desktop
- AWS CLI v2
- Python 3.12+ com a biblioteca `boto3` (`pip install boto3`)

## Como executar (Caminho A — ElasticMQ)

1. **Subir o servidor ElasticMQ:**
```powershell
docker run --rm -p 9324:9324 softwaremill/elasticmq-native
```

2. **Configurar credenciais locais e criar a fila `guias` com Visibility Timeout de 15s:**
```powershell
$env:AWS_ACCESS_KEY_ID="x"
$env:AWS_SECRET_ACCESS_KEY="x"
$env:AWS_DEFAULT_REGION="us-east-1"

aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 --endpoint-url http://localhost:9324
```

3. **Iniciar um ou mais consumidores (em terminais separados):**
```powershell
python consumidor.py
```

4. **Executar o produtor (envia 20 pedidos válidos e 1 inválido):**
```powershell
python produtor.py
```

## Evidências

- **Criação da fila:** ![Fila criada](evidencias/01-fila-criada.png)
- **Um consumidor e reentrega após visibility timeout:** ![Um consumidor](evidencias/02-um-consumidor-reentrega.png)
- **Dois consumidores dividindo a carga:** ![Dois consumidores](evidencias/03-dois-consumidores-divisao.png)

## Perguntas e Respostas

### 1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?
O `delete_message` funciona basicamente como um recibo de confirmação (o famoso *ack*), avisando para a fila que o serviço já foi finalizado com sucesso. Se o consumidor apagasse a mensagem assim que fizesse a leitura — antes de terminar o processamento — e acontecesse algum erro no meio do caminho (como no caso da mensagem inválida sem o `requisicaoId` ou se o servidor caísse), essa mensagem seria perdida para sempre. Como ela já teria sido removida da fila, não teria como ser recuperada nem reprocessada depois.

### 2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?
No nosso teste com 20 mensagens, a carga acabou se dividindo por igual entre os dois processos rodando (10 mensagens foram para o PID `22868` e 10 para o PID `20548`). Porém, a ordem numérica exata não foi mantida: por exemplo, enquanto um consumidor processava a `009`, `010` e `012`, o outro pegou a `011` ao mesmo tempo.

Isso acontece porque usamos uma fila padrão (*Standard Queue*). Segundo a documentação do Amazon SQS, as filas padrão oferecem apenas uma ordenação de "melhor esforço" (*best-effort ordering*). Elas até tentam entregar na sequência em que foram enviadas, mas como a arquitetura é distribuída e temos mais de um consumidor lendo em paralelo, as mensagens podem chegar fora de ordem. Se a ordem exata fosse obrigatória, teríamos que usar uma fila FIFO.

### 3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?
Como o SQS garante a entrega "pelo menos uma vez" (*at-least-once*), o sistema precisa estar preparado para receber mensagens duplicadas. Isso exige que o nosso consumidor seja idempotente — na prática, significa que se ele processar a mesma mensagem duas ou três vezes, o resultado final tem que ser exatamente o mesmo de ter processado uma única vez, sem gerar guias médicas duplicadas.

Para resolver isso no código, a gente salvaria o `requisicaoId` (como o `R-001`) em um banco de dados ou cache rápido (como um Redis ou DynamoDB) usando uma chave única antes de emitir a guia. Assim, toda vez que chegasse uma mensagem, o consumidor checaria primeiro se aquele ID já está registrado. Se já estiver, ele ignora a emissão da guia e apenas chama o `delete_message` para limpar a fila.

### 4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?
O *visibility timeout* (que deixamos configurado em 15 segundos) é um tempo de bloqueio: quando um consumidor lê uma mensagem, ela fica "invisível" para os outros consumidores durante esses 15 segundos, dando tempo suficiente para o código processar tudo e apagá-la. No teste com a mensagem inválida (sem `requisicaoId`), o código deu erro, lançou uma exceção e não chegou na linha do `delete_message`. Quando os 15 segundos acabaram, o SQS entendeu que houve falha e devolveu a mensagem para a fila, aumentando o contador de tentativas (`ApproximateReceiveCount` indo para `1`, `2`, `3`...).

É exatamente para evitar que uma mensagem com erro fique travando a fila nesse loop infinito que existe a DLQ (*Dead-Letter Queue*, ou Fila de Mensagens Mortas). A gente configura um limite máximo de tentativas (`maxReceiveCount`, por exemplo, 3 vezes). Se a mensagem falhar 3 vezes seguidas, o SQS tira ela da fila principal e joga automaticamente para a DLQ, onde a equipe pode analisar o bug com calma sem atrapalhar o fluxo normal do sistema.

### 5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?
Na chamada síncrona (tipo uma requisição HTTP REST direta), o sistema do hospital faz o pedido e fica travado esperando o serviço de guias processar tudo e devolver a resposta na hora. Já na abordagem assíncrona com o SQS, o hospital só joga o pedido na fila, recebe um "ok, recebi" na mesma hora e segue a vida, enquanto os consumidores processam as guias em segundo plano.
- **O que se ganha:** Desacoplamento (um sistema não depende do outro estar 100% online no mesmo segundo), muita resiliência (se o gerador de guias cair, os pedidos ficam salvos na fila sem perda de dados) e facilidade para lidar com picos de acesso (se chegar muita requisição de uma vez, é só subir mais instâncias do consumidor para dar vazão).
- **O que se perde:** A resposta imediata (o hospital não pega a guia pronta na mesma requisição, precisando consultar o status depois ou esperar uma notificação/webhook) e ganha-se uma complexidade maior na arquitetura, já que agora precisamos gerenciar fila, configurar *visibility timeout*, criar DLQ e garantir idempotência no código.

## Uso de IA
- **Ferramenta utilizada:** Google Gemini (conforme diretriz PO-CESAR-021).
- **Finalidade:** Apoio na configuração dos comandos do ElasticMQ e AWS CLI no PowerShell, ajustes nos scripts Python e estruturação do `README.md`.
- **Validação:** Comandos e scripts executados localmente no Windows/Docker, validando a divisão de carga entre consumidores e a reentrega após o *visibility timeout*.
