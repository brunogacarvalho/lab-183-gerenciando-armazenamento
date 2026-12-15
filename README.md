# Lab 20 - Lab 183 - Gerenciando Armazenamento

Documentação do laboratório prático **Gerenciando Armazenamento**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Problema / Contexto

Em ambientes corporativos na nuvem, depender de backups manuais para discos de servidores (volumes Amazon EBS) gera dois problemas: risco de esquecimento na criação das cópias e acúmulo desnecessário de snapshots antigos que aumentam a fatura mensal. Além disso, arquivos armazenados nos servidores precisam de uma camada extra de proteção para que uma exclusão acidental não cause perda definitiva de dados.

O desafio deste laboratório foi automatizar tanto a criação quanto a limpeza periódica de backups de disco (snapshots) e configurar uma sincronização versionada de arquivos com o Amazon S3 para permitir recuperação imediata em caso de exclusão.

## 2. Objetivo

Automatizar a criação recorrente de snapshots do **Amazon EBS** via **AWS CLI** e agendador **cron**, aplicar uma política de retenção em **Python** para manter apenas as duas cópias mais recentes, sincronizar arquivos de um volume EBS com um bucket **Amazon S3** e recuperar um arquivo excluído utilizando o **versionamento do S3**.

## 3. Solução

A solução foi dividida em duas frentes integradas de proteção de dados:

- **Automação e Retenção de Snapshots (`Command Host`):** Criação de um snapshot inicial consistente após parar a instância `Processor`, configuração de uma tarefa agendada no `cron` para gerar snapshots automaticamente a cada minuto e execução do script `snapshotter_v2.py` para apagar as cópias excedentes e reter apenas os 2 snapshots mais recentes.
- **Acesso Seguro sem Chaves (Princípio do Menor Privilégio):** Associação da IAM Role `S3BucketAccessRole` diretamente à instância `Processor`, permitindo que o servidor envie e recupere arquivos no bucket `bruno-edn-15-12-26` sem armazenar credenciais fixas no sistema.
- **Sincronização e Recuperação Versionada (`Processor` + S3):** Ativação do versionamento no bucket S3, envio dos arquivos locais via `aws s3 sync`, simulação de exclusão propagada com `--delete` e restauração exata do `file1.txt` a partir do seu `VersionId` histórico.

## 4. Ferramentas

- **Amazon EBS e EBS Snapshots:** Armazenamento em bloco da instância `Processor` e cópias incrementais de backup.
- **Amazon S3 e S3 Versioning:** Armazenamento de objetos (`bruno-edn-15-12-26`) com histórico de versões para recuperação contra exclusões.
- **Amazon EC2 e AWS IAM:** Instâncias `Command Host` e `Processor`, além da IAM Role `S3BucketAccessRole`.
- **AWS CLI:** Comandos `ec2` (`describe-instances`, `create-snapshot`, `describe-snapshots`) e `s3`/`s3api` (`sync`, `put-bucket-versioning`, `list-object-versions`, `get-object`).
- **Linux (`cron` e `crontab`) e Python 3.8:** Agendamento automático de tarefas e execução do script `snapshotter_v2.py` para política de retenção.

## 5. Resultado

Todas as rotinas de backup, retenção e recuperação funcionaram conforme esperado:
- Os snapshots da instância `Processor` foram gerados automaticamente pelo `cron` e filtrados pelo script Python, mantendo apenas os 2 mais recentes ativos no painel.
- A pasta local `files/` foi sincronizada com o bucket `bruno-edn-15-12-26` utilizando as permissões temporárias da IAM Role.
- Mesmo após deletar `file1.txt` localmente e sincronizar a exclusão com `aws s3 sync --delete`, o arquivo foi recuperado intacto através de seu `VersionId` e reenviado para o bucket.

### Evidências

#### Snapshots concluídos após execução da política de retenção
![Snapshots concluídos no console Amazon EC2](images/01_ebs_snapshots_retention.png)

#### Bucket Amazon S3 com arquivos sincronizados e versionamento ativo
![Arquivos restaurados no bucket Amazon S3](images/02_s3_bucket_versioning_files.png)

#### Recuperação de versão excluída e sincronização via AWS CLI
![Restauração de versão no S3 via AWS CLI](images/03_s3_sync_and_version_restore_cli.png)

#### Instância Processor configurada com a IAM Role S3BucketAccessRole
![IAM Role associada à instância Processor](images/04_ec2_iam_role_and_cron_script.png)

## 6. Aprendizados

- **Consistência antes do snapshot inicial:** Parar a instância EC2 (`stop-instances`) antes de tirar o primeiro snapshot evita que dados em trânsito na memória deixem o sistema de arquivos inconsistente.
- **Cuidado com a opção `--delete` no `aws s3 sync`:** O parâmetro `--delete` faz o bucket espelhar exatamente a pasta local, removendo na nuvem qualquer arquivo apagado no servidor; por isso, ativar o **S3 Versioning** funciona como rede de segurança essencial contra exclusões acidentais.
- **Desativação do `cron` após testes:** Como um agendamento `* * * * *` cria um novo snapshot a cada minuto, remover o crontab (`crontab -r`) após a validação e combinar o agendamento com um script de limpeza (`snapshotter_v2.py`) evita acúmulo desnecessário de recursos.

## 7. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-183-gerenciando-armazenamento/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 8. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.
