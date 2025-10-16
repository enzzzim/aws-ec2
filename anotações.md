# 🖥️ Anotações Amazon EC2

## 📖 Conceitos Fundamentais

### O que é EC2?
- Serviço de computação em nuvem escalável
- Permite executar máquinas virtuais (instâncias)
- Total controle sobre capacidade de computação

### 🔧 Componentes Principais

#### Tipos de Instâncias
t2.micro - Burstable, ideal para dev/test
m5.large - Uso geral, aplicações enterprise
c5.xlarge - Computação otimizada
r5.2xlarge - Memória otimizada

text

#### Security Groups
- Firewall virtual para instâncias
- Regras de entrada e saída
- Estado (permite tráfego de retorno)

#### Key Pairs
- Par de chaves SSH para acesso
- Chave privada fica com usuário
- Chave pública fica na AWS

## ⚡ Configuração Prática

### Launch Template Básico

{
  "InstanceType": "t2.micro",
  "ImageId": "ami-0c02fb55956c7d316",
  "KeyName": "minha-key-pair",
  "SecurityGroupIds": ["sg-123456"],
  "InstanceInitiatedShutdownBehavior": "stop"
}
📊 Modelos de Preços
On-Demand: Pago por hora de uso

Reserved: Desconto por compromisso (1-3 anos)

Spot: Lances por capacidade ociosa

Savings Plans: Desconto flexível por uso consistente

🛠️ Comandos AWS CLI Úteis

# Listar instâncias
aws ec2 describe-instances

# Iniciar instância
aws ec2 run-instances --image-id ami-xxx --instance-type t2.micro

# Parar instância
aws ec2 stop-instances --instance-ids i-123456

# Terminar instância
aws ec2 terminate-instances --instance-ids i-123456
🔄 Gerenciamento do Ciclo de Vida
Launch → Configurar e iniciar

Connect → Acessar via SSH/RDP

Manage → Monitorar e ajustar

Stop/Start → Pausar e retomar

Terminate → Encerrar permanentemente