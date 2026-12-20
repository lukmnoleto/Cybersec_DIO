# Cybersec_DIO
Projeto prático de cibersegurança com Kali Linux, Medusa e Metasploitable 2 (VirtualBox em rede host-only). Simulação documentada de ataques de força bruta em FTP, formulário web (DVWA) e password spraying em SMB com enumeração de usuários, incluindo wordlists, comandos, validação de acessos e medidas de mitigação.
1. Configuração do Ambiente (VirtualBox)
VM	Função	Interface de Rede	Exemplo de IP (Host-Only)
Kali Linux	Atacante (medusa, nmap, enum4linux)	Host-Only Adapter (vboxnet0)	192.168.56.10
Metasploitable 2	Alvo (FTP, SMB e DVWA)	Host-Only Adapter (vboxnet0)	192.168.56.20

No VirtualBox:

Vá em Ferramentas → Rede → Redes Exclusivas de Hospedeiro (Host-Only) e confirme a rede 192.168.56.0/24 (com DHCP ativo ou IP estático).
Nas configurações de ambas as VMs, defina o Adaptador 1 como Placa em modo exclusivo de hospedeiro (Host-Only).
