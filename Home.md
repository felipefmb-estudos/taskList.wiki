https://aws.amazon.com/pt/ec2/
http://bit.ly/cloud_itau_aws
https://aws.amazon.com/pt/ebs/volume-types/
Amazon Elastic Block Store: https://aws.amazon.com/ebshttps://aws.amazon.com/ebs
Link sobre o Amazon S3 e suas classes: https://aws.amazon.com/s3/
https://aws.amazon.com/s3/storage-classes/?nc=sn&loc=3
Link sobre o Amazon Aurora: https://aws.amazon.com/pt/rds/aurora/
Link sobre o Amazon DynamoDB: https://aws.amazon.com/dynamodb/
Sobre o Amazon CloudFormation: https://aws.amazon.com/pt/cloudformation/
Parceiros do AWS Direct Connect: https://aws.amazon.com/pt/directconnect/partners/
Sobre o Amazon Route 53: https://aws.amazon.com/pt/route53/
Sobre a AWS Lambda: https://aws.amazon.com/pt/lambda/
https://aws.amazon.com/pt/compliance/
https://aws.amazon.com/compliance/programs/?nc1=h_ls
https://aws.amazon.com/pt/artifact/
Sobre a prova AWS Cloud Practitioner: https://aws.amazon.com/pt/certification/certified-cloud-practitioner/
Pessoal, sobre o Amazon Shield https://aws.amazon.com/pt/shield
Free Tier: https://aws.amazon.com/pt/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc
Nível gratuito da AWS: https://aws.amazon.com/pt/free/
Calculadora da AWS: https://calculator.aws/#/
AWS Well-Architected: https://aws.amazon.com/pt/architecture/well-architected/?wa-lens-whitepapers.sort-by=item.additionalFields.sortDate&wa-lens-whitepapers.sort-order=desc
AWS Training https://www.aws.training/

24/02/2021
Anotações treinamento AWS

O que é a nuvem aws -> Entrega de recursos de ti sob demanda pela internet em um podelo que vc paga apenas pelo que vc usa(pay-as-you-go)

On premisses
Fiz a compra de td o hardware, eu fiz a instalação eu sou responsável por td

Híbrido:
Datacenter conectado a numve e consumindo a alguns serviços

Nuvem


Benefícios da nuvem aws
Empresas migram pra nuvem para buscar vantagem competitiva

Região: Área geografica separada, onde tem os datacenter. Hoje, tem 24 regiões
Os datacenters moram em uma zona de disponibilidade
Uma área de disponibilidade mora dentro de uma região
Cada região, tem pelo menos duas AZs

tem pelo menos um datacenter por AZs
Existem atualmente 77 zonas de disponibilidades

Existem serviços globais, não moram em AZs

Existem um pouco mais de 220 pontos de presença

Critérios para determinar uma região:
Governança de dados, requisitos legais
Latência: onde estão os clientes
Serviços disponíveis na região:
Custos: Variam por região


Interfaces de gerenciamento AWS
Console
CLI
SDKs


Conceitos básicos da nuvem
* Jornada para nuvem
* 


Serviços core
 * Crie sua infraestrutura:
  * EC2(Elastic Cloputing Cloud) - O que é Amazon EC2? -> Ela dá capacidade computacional segura, elástica de serviço computacional
    * Benefícios: 
	  * Elçasticidade:?  Elas moram nas zonas de disponibilidade. BOa prática é trabalhar com pelo menos duas Zonas de disponibilidade(AZ)
	  * Controle: Lanço quando preciso, paro quando quero e posso restartar novamente quando for interessante
  	    * Terminate: Encerra de vez a interação com a instância -> Descarta o recurso.
	  * Flexibilidade: 
	  * Integrado: POde conversar com grande parte de serviços da aws, como banco, armazenamento de arquiovos estáticos
	  * Confiável: 99,99% disponibilidade em cad região aws
	  * Seguro: 
	  * Baixo custo: Vai gastar apenas pelo que usa e tem serviços que são free tier
	  * Fácil
    * Toda intância EC2 nasce a partir de uma imagem AMI(Amazon Machine Image)
        * Sempre que possível trabalhar com a geração mais recente, é mais novo, mais rápido e mais barato.
  * Armazene seus dados
    * EBS(Amazon Elastic Block Store) - 
	  * Armazenamento em bloco persistente para instâncias
	  * Protegido por replicação
	  * Diferentes tipos de discos - SSDs
	                                   Volumes SSD de IOPS provisionados(IO1)
									   Volumes SSD de uso geral(gp2)
	                               - HDD
								       Volumes HDD otimizados para taxa de transferência(st1)
									   Volumes HDD frios(SC1)
      * Aumente ou diminua a escala em minutos - pago pelo que eu provisiono
	  * Funcionalidade de snapshot - snapshot é como se fosse uma foto, um backup do que eu tenho no meu ebs
	  * Criptografia disponível
	* EFS(Amazon Elastic File System) - Um sistema de arquivos nativo da nuvem, escalável e elástico para Linux
	* S3(Amazon Simple Storage Service) - Os dados são armazenados como objetos dentro de Buckets
	  * Tudo é objeto dentro do S3
	  * Mora dentro de uma região
	  * Armazenamento ilimitado
	    * Objeto único limitado a 5tb
      * 99,999999999% de durabilidade
	  * Acesso granular a buckets e objetos
	  * Aceita qualquer formato
	  * Nome do bucket tem que ser únic globalmente
	  * Cenários comuns do S3 -> 
	      Backup e armazenamento
		  Hospedagem de aplicações
		  Hospedagem de mídia
		  Entrega de software
	  * S3 Glacier - Serve para armazenamento de dados de longa retenção, não é disponibilidade imediamenta, quando precisa, demora de 3 a 5 horas para ficar disponível.
	  é possível configurar o arquivamente no S3 para o Glacier. -> Usando Vault Lock é travado para exclusão.
	    * Fluxos de trabalho de ativos de mídia(Filmagem de vídeos de segurança)
		* Arquivamente de informações de saúde
		* Arquivamente para fins normaticos e de conformidade
		* Armazenamento de dado científicos
		* Preservação digital
		* Substituição da fita magnética
       
Exemplo de arquitetura
  Instance Store -> Armazenamento que mora dentro da instância EC2.
                 -> Por morar dentro da instância EC2, tem IOPs otimizados
				 -> É temporário, ao desprovisionar perde os dados
				 
    * Redes:
	  * Amazon VPC(Virtual Private Cloud)
	    Internet gateway -> Comunica as subnets com a internet
		Subnet pública -> possui comunicação com internet
		Subnet privada -> Não possui comunicação com internet de forma automática.
		
	    Camadas de segurança -> São trÊs
		  * 
		  * NACL -> 
		  * Security Group -> Protege os recursos de uma subnet dentro de uma vpc -> POr padrão, tudo que entra pode sair
  
  Criação na nuvem
   Vá além de servidores e armazenamento
     Monitorar outros recursos da aws
	   Amazon CloudWatch
	     * Monitora
		   * 
	   Amazon EC2 AutoScaling -> O EC2 AutoScaling ajusta a capacidade conforme necessário
	   Aumente a escala para picos
	   Reduza a escala horizontal em horários de pico
	   Substitua instânciascom, problemas
	   Paguie somente pelo o que usar
	   MOnitore a integridade das instâncias em e3xecução
	   Substitua instâncias danificadas automaticamente
	   Capacidade de balanceamento nas zonas de disponibilidade
	   
	   Amazon Elastic Load Balancing - Distribui automaticamente o tráfego entre vários destinos
	    - Alta disponibilidade
		- Faz verificação de integridade da instância(Health Check)
		- Terminação SSL/TLS
		- Monitoramento operacional
   
       RDS(Amazon Relational Database Service) -> Um serviço de banco de dados que facilita a configuração, a operação e o ajuste de escala de um banco de dados 
	     Facilmente escalável
		 Correção automática de software
		 
	   
	   Amazon Aurora -> Banco de dados relacional de nível enterprise
	                 -> Compatível com MySQL ou PostgreSQL
					 -> Até cinco vezes mais rápido que os bancos de dados MySQL padrão
					 -> Backup contínuo para o S3Até 15 réplicas de leitura de baixa latência
					 
		Amazon DynamoDB -> Serviço de banco de dados NoSQL rápido e flexível para qualquer escala
		  * Totamente gerenciado
		  * Consutlas de baixa laténcia
		  * Controle de acesso granular
		  * Opções regionais e globais
	    
		Amazon ElasticCache -> Armazenamento de dados na memória compartível com memcached ou redis gerenciado 
		  * Red
	   
  
	  
		Automatize a implantação

Infraestrutura como código -> 
AWS CloudFormation  -> 
					-> PErmite que escreva a estrutura em um formato de texto(yaml ou json)
					
Elastic Bean Stalk vs CloudFormation -> 		 

