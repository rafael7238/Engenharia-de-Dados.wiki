**AWS S3**
S3 permite que as pessoas armazenem objetos(arquivos) em buckets.
Buckets devem ter um nome único global
     <bucket>/vendas.csv
     <bucket>/pasta1/pasta2/vendas.csv
Tamanho máximo de um objeto é 5TB
É permitido criar Tags.

No S3, criamos um Data Lake.
Tamanho infinito, sem provisionamento(paga pelo uso)
S3 é desacoplado do processamento (Ec2, Amazon Athena, Amaxon RedShit spectrum, Aws Glue, Amazon Rekognition).
Armazena qualquer tipo de arquivos ( Csv, Json, Parquet, ORC, Avro, Protobuf).

*Particionamento*
Serve para acelerar consultas em intervalos (Aws Athena)
* Por Data -> S3://<bucket>/vendas/ano/mes/dia/hora/venda_00.csv
* Por Produto -> S3://<bucket>/vendas/234565/venda_00.csv

O próprio Aws glue faz essa partição.

**S3 Storage - Camadas**
* Muda a cada muda o preço.
* Amazon S3 Standard - Uso Geral
*           Acesso Infrequente (IA) 
*           One Zone -> Acesso Infrequente ( Em uma única zona do Sw)
*           Camada Inteligente (Amazon decide onde insere os dados para otimizar os preços)
*           Glacier -> Arquivos que quero arquivar. Que não usa muito.
* É possível criar automatização dos dados para ficar migrando de uma camada para outra.

**Segurança**
* 4 Métodos de criptografia nos objetos no S3
1. SSE-S3 -> Service Security Encripton -> Servidor AWS que cuida das chaves e gerencia.
2. SSE-KMS -> Serviço de Gestão de Chaves do AWS para gerenciar as Chaves criptográficas.
1. 1. 1. Segurança Adicional
1. 1. 2. Trilha de auditoria para o uso da chave KMS
3. SSE-C -> Quando o gerenciamento das chaves são feitas por mim 
4. Criptorgrafia no cliente

**SSE-S3 e SSE-KMS são os usados mais**

**Segurança S3**
1. Baseada em Usuário (IAM)
2. Baseada em Recursos
2.1 Políticas de Buckets -> Regras abrangentes de buckets.
2.2 ACL (Lista de Controle de Acesso a Objeto) -> Controle mais detalhado.
2.3 Lista de Controle ao Bucket