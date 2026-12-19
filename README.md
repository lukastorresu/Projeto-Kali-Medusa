# Simulação de Ataques de Autenticação com Medusa e Kali Linux

Projeto prático do desafio da DIO focado em auditoria defensiva e compreensão de ataques contra autenticação (**FTP** e **SMB**) em ambiente virtualizado isolado.

## Conceitos abordados
- **Ataque de dicionário e força bruta pura:** testes com listas curadas vs. permutações.
- **Ataque híbrido / mangling rules:** variações previsíveis de senhas.
- **Password spraying vs. credential stuffing:** reutilização de senhas comuns em múltiplos usuários vs. pares vazados de outras bases.

## Ambiente de laboratório
- **Hypervisor:** Oracle VirtualBox (rede isolada Host-Only).
- **Atacante:** Kali Linux (`192.168.56.102`, usuário `luke`).
- **Alvo:** Metasploitable 2 (`192.168.56.101`).

## Execução e evidências
1. **FTP (`ftp`):** verificação de autenticação no serviço FTP do alvo (`192.168.56.101`). Evidência registrada em `images/02-medusa-ftp.png`.

   ![Evidência da simulação FTP](images/02-medusa-ftp.png)

2. **SMB (`smbnt` - spraying):** avaliação de *password spraying* e comportamento de bloqueio no serviço SMB do alvo (`192.168.56.101`). Evidência registrada em `images/04-medusa-smb-spray.png`.

   ![Evidência da simulação SMB](images/04-medusa-smb-spray.png)

## Mitigações recomendadas
- **Bloqueio progressivo e rate limiting:** *throttling* por IP/usuário e políticas de *lockout* de contas.
- **MFA (autenticação multifator):** reduz o impacto de senhas fracas e *credential stuffing*.
- **Política de senhas e higiene de serviços:** desativar FTP em claro (preferir SFTP), restringir SMB na rede, exigir assinatura SMB e monitorar logs (`auth.log`, SIEM, Fail2Ban).
- **Detecção de *password spraying*:** monitoramento contínuo e alertas para falhas repetidas de logon em múltiplos usuários.

## Aviso legal
Todo o laboratório foi executado exclusivamente em máquinas virtuais locais para fins educacionais.
