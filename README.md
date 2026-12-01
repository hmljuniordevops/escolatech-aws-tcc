# Escola Tech — Infraestrutura Cloud Resiliente e Elástica (AWS)

Implementação de arquitetura web de alta disponibilidade, tolerante a falhas e orientada a FinOps na **Amazon Web Services (`us-east-1`)** para a plataforma de ensino **Escola Tech**.

## 1. Estrutura de Diretórios por Função
* `infra/cloudformation/01-iam-seguranca/`: Políticas IAM e controle de acesso (MFA).
* `infra/cloudformation/02-rede-vpc-sg/`: VPC Multi-AZ (`10.0.0.0/16`), Subnets Públicas/Privadas, IGW, NAT Gateway e Security Groups encadeados.
* `infra/cloudformation/03-devops-alb-asg/`: Launch Template (`t3.micro` + Nginx), Target Group, Application Load Balancer e Auto Scaling Group.
* `infra/cloudformation/04-observabilidade-finops/`: Dashboards CloudWatch, Alarmes e AWS Budgets.
* `infra/terraform/`: Espaço reservado para módulos IaC opcionais.
* `scripts/testes-carga/`: Scripts para simulação de picos de tráfego e validação de elasticidade.
* `docs/diagramas/` e `docs/apresentacao/`: Diagramas de arquitetura e slides da banca.
* `docs/evidencias/`: Capturas de tela e logs organizados por etapa de entrega.

## 2. Governança e Padrões
* **Região Primária:** `us-east-1`
* **Convenção de Nomenclatura (`Name`):** `escolatech-<env>-<squad>-<recurso>`
* **Tags Obrigatórias:** `Project=escolatech`, `Environment`, `Squad`, `Owner`, `CostCenter=cc-escolatech-01`, `ManagedBy`

## 3. Registro de Identificadores AWS (Preencher após Deploy de Rede)
| Componente | Nome Padronizado | Resource ID (AWS) | Especificação / Regra |
| :--- | :--- | :--- | :--- |
| **VPC** | `escolatech-prd-net-vpc` | `pendente` | `10.0.0.0/16` |
| **Internet Gateway** | `escolatech-prd-net-igw` | `pendente` | Anexado à VPC principal |
| **NAT Gateway** | `escolatech-prd-net-nat` | `pendente` | Alocado em `sub-pub-1a` |
| **Subnet Pública A** | `escolatech-prd-net-sub-pub-1a` | `pendente` | `10.0.1.0/24` (`us-east-1a`) |
| **Subnet Pública B** | `escolatech-prd-net-sub-pub-1b` | `pendente` | `10.0.2.0/24` (`us-east-1b`) |
| **Subnet Privada A** | `escolatech-prd-net-sub-priv-1a` | `pendente` | `10.0.11.0/24` (`us-east-1a`) |
| **Subnet Privada B** | `escolatech-prd-net-sub-priv-1b` | `pendente` | `10.0.12.0/24` (`us-east-1b`) |
| **Security Group (ALB)** | `escolatech-prd-sec-alb-sg` | `pendente` | Inbound: `TCP 80` (`0.0.0.0/0`) |
| **Security Group (EC2)** | `escolatech-prd-sec-ec2-sg` | `pendente` | Inbound: `TCP 80` (`Source: alb-sg`) |
