Existem três configurações possíveis:

1) Não utilizar aws

A primeira estratégia é a mais comum. As imagens são armazenadas no servidor físico. Quando necessário manipular, por exemplo, gerar um thumb, existe um arquivo que abre imagem salva, redimensiona e exibe como saída. Ex.: img.php?img=344

img.php -> abre o arquivo no servidor -> processa a imagem -> devolve

Para configurar, basta deixar o parâmetro de configuração: ___AppS3FILES = ""

2) Utilizar imagens em tempo de execução

Este método salva as imagens na AWS S3. Quando necessário realizar uma thumb, ele baixa a imagem para o servidor, executa o arquivo de manipulação (fazendo download da imagem), faz upload da thumb para o S3 e então retorna a url do arquivo no bucket de dados.

3) Utilizar a estratégia de processamento de imagens por lambda

Basta configurar o método 

Para mais informações, ler o artigo: https://aws.amazon.com/pt/blogs/compute/resize-images-on-the-fly-with-amazon-s3-aws-lambda-and-amazon-api-gateway/
Obs.: Alterar a regra de "Add Bucket Policy" e "Create a custom role > View Policy Document" conforme explicado na página.
