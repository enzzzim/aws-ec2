# Registro Cronológico — Laboratórios AWS EC2

> Documentação passo a passo das práticas realizadas durante o laboratório.

---

## 📅 16/10/2025 — Criação do Ambiente Inicial

**Objetivo:** Configurar o primeiro ambiente EC2 e entender os fundamentos do console AWS.

**Passos realizados:**
1. Acesso ao console da AWS  
2. Navegação até o serviço **EC2**  
3. Criação da instância `t2.micro` (Amazon Linux 2)  
4. Download da chave privada (`lab-ec2-key.pem`)  
5. Conexão via SSH no terminal:
```bash
ssh -i "lab-ec2-key.pem" ec2-user@<IP-PÚBLICO>
sudo yum update -y
