```markdown
# Insights e Boas Práticas — AWS EC2

> Observações, decisões e lições aprendidas durante o laboratório EC2.

---

## 🔹 Segurança e Acesso
- **Chaves SSH:** Sempre armazenar `.pem` com permissão segura (`chmod 400`)  
- **Security Groups:** Restringir acesso SSH ao IP do usuário  
- **Elastic IP:** Útil para manter endereço fixo após reinicialização

---

## 🔹 Backup e Persistência
- **Snapshots EBS:** Incrementais, reduzem tempo e custo após o primeiro backup  
- **Restaurabilidade:** Snapshots podem gerar novos volumes rapidamente  
- **Recomendação:** Nomear snapshots com padrão `lab-<data>-<volume-id>` para rastreabilidade

---

## 🔹 Custos e Gestão
- Volumes EBS e snapshots geram cobrança — sempre limpar recursos de teste  
- Automatizar shutdown ou exclusão de instâncias pode economizar valores significativos

---

## 🔹 Automação e Próximos Passos
- Scripts `User Data` ou AWS CLI podem automatizar criação de instâncias e montagem de volumes  
- Lambda ou CloudWatch Events podem automatizar snapshots periódicos  
- Testar integração EC2 + S3 para backup de dados

