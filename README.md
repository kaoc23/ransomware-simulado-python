> **AVISO IMPORTANTE — AMBIENTE CONTROLADO E USO EXCLUSIVAMENTE EDUCACIONAL**
>
> Este projeto foi desenvolvido e testado **exclusivamente em ambiente controlado para estudo**.
> **Não é permitido**, sob nenhuma hipótese, utilizar este código ou os conceitos aqui demonstrados fora de um ambiente autorizado, contra a lei, em documentos reais, em sistemas de terceiros ou em outros computadores sem consentimento explícito.
> O uso indevido de scripts de criptografia ou simulação de malware pode configurar crime e gerar responsabilização civil e penal.

# Simulação Educativa de Ransomware em Python

Implementação conceitual e segura de um **ransomware simulado** usando `cryptography` (Fernet), restrita à pasta `sandbox_arquivos/`[cite: 1, 3].

## Contexto da Entrega
Devido ao prazo para configurar o **VirtualBox**, a simulação foi adaptada para execução local isolada em Python, preservando os objetivos de criptografia, nota de resgate, recuperação e análise defensiva[cite: 1].

## Como Testar (Somente em Ambiente Controlado)
```bash
pip install -r requirements.txt
python ransomware_sim/lab_ransomware.py
```
- Escolha `1` para gerar arquivos fictícios, criptografá-los e criar `LEIA_ME_RESGATE.txt`[cite: 1].
- Escolha `2` para descriptografar com a chave local e remover a nota.

## Defesa e Mitigação
- **Backup offline/imutável:** garante recuperação sem depender de chave do atacante.
- **EDR / Antivírus:** bloqueia leitura/reescrita em massa e comportamentos anômalos[cite: 1].
- **Privilégio mínimo e segmentação:** limita o raio de impacto em pastas críticas e redes[cite: 1].
- **Conscientização:** reduz entrada inicial via phishing e anexos maliciosos[cite: 1].
