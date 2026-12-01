# Atividade Individual 2 — Mensageria (Rota Vital)

**Disciplina:** Infraestrutura de Software — ADS CESAR School (2026.2)  
**Caminho escolhido:** Caminho A — ElasticMQ local via Docker (compatível com a API do Amazon SQS)

---

## Estrutura do Repositório

    atividade-mensageria/
    ├── consumidor.py
    ├── produtor.py
    ├── README.md
    └── evidencias/
        ├── 01-elasticmq-servidor.png
        ├── 02-fila-criada.png
        ├── 03-produtor.png
        ├── 04-um-consumidor.png
        └── 05-dois-consumidores.png

---

## Como Executar

### Pré-requisitos
- Docker
- AWS CLI v2
- Python 3.12+ e boto3

### Passo a passo
1. Subir o servidor ElasticMQ:

    docker run --rm -p 9324:9324 softwaremill/elasticmq-native

2. Configurar credenciais locais e criar a fila `guias` com `VisibilityTimeout` de 15 segundos:

    export AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x AWS_DEFAULT_REGION=us-east-1
    aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 --endpoint-url http://localhost:9324

3. Iniciar um ou mais consumidores (em terminais separados):

    python consumidor.py

4. Publicar os pedidos de teste (20 válidos e 1 inválido):

    python produtor.py

---

## Respostas das Perguntas

### 1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?
O `delete_message` funciona como a confirmação (*ack*) para a fila de que a guia foi emitida com sucesso. Se o consumidor apagasse a mensagem logo ao recebê-la e ocorresse qualquer erro de validação, queda de energia ou falha no processo antes de concluir a emissão, aquela requisição seria perdida definitivamente e o hospital ficaria sem a guia.

### 2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?
Nos testes realizados com dois consumidores simultâneos (PIDs 26101  e 26127), os 20 pedidos válidos foram divididos entre os dois processos (EX: 10 para cada um) e a ordem numérica sequencial não foi mantida. Segundo a documentação do Amazon SQS, filas padrão (*Standard*) oferecem ordenação por melhor esforço (*best-effort*), o que significa que tentam preservar a ordem de envio, mas não garantem entrega estritamente FIFO, especialmente quando múltiplos consumidores leem lotes em paralelo.

### 3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?
A entrega pelo menos uma vez (*at-least-once*) exige que o consumidor esteja preparado para receber mensagens duplicadas sem gerar efeitos colaterais repetidos (como emitir duas guias diferentes para a mesma requisição). Para tornar o consumidor idempotente, eu usaria o `requisicaoId` como identificador único: antes de gerar a guia, o consumidor verificaria no banco de dados (com restrição `UNIQUE` em `requisicaoId`) se aquela requisição já foi processada. Caso já exista, ele ignora o reprocessamento e chama `delete_message` para remover a duplicata da fila.

### 4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?
Quando um consumidor lê a mensagem sem `requisicaoId`, o ElasticMQ oculta essa mensagem dos demais consumidores por 15 segundos (*visibility timeout*) para evitar processamento simultâneo. Como a função `processar` lança uma exceção antes do `delete_message`, a confirmação nunca acontece; ao final dos 15 segundos, a mensagem volta a ficar visível na fila e é reentregue (incrementando o `ApproximateReceiveCount` a cada tentativa). Uma DLQ (*Dead-Letter Queue*) serve para receber automaticamente mensagens que falham repetidas vezes após um número máximo de tentativas (`maxReceiveCount`), evitando que uma mensagem inválida fique em loop infinito consumindo recursos da fila principal e permitindo analisar o erro depois.

### 5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?
Na chamada síncrona, o sistema do hospital envia o pedido e fica aguardando a resposta imediata do emissor de guias; se o serviço cair ou ficar lento, o atendimento no hospital trava junto. Na comunicação assíncrona com fila, o hospital apenas publica o pedido na fila e segue sua operação. **Ganha-se** desacoplamento entre serviços, tolerância a falhas temporárias, absorção de picos de tráfego e facilidade para escalar adicionando mais consumidores. **Perde-se** a resposta imediata no mesmo instante da requisição, exigindo que o hospital consulte o status depois ou receba uma notificação, além de adicionar complexidade para lidar com duplicidades, reentregas e DLQ.

---

## Uso de IA (PO-CESAR-021)

- **Ferramenta utilizada:** Gemini.
- **Finalidade:** Apoio na configuração do ambiente no Arch Linux, revisão dos scripts em Python (`boto3`) e organização da estrutura do README.
- **Como foi validado:** Todos os comandos e scripts foram executados localmente no Arch Linux com ElasticMQ em Docker, conferindo os logs de entrega, os PIDs dos dois consumidores e o comportamento do `ApproximateReceiveCount` nas reentregas, além de revisar e adaptar as respostas com base na documentação oficial do Amazon SQS.
