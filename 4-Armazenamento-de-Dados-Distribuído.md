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
