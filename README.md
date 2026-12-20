# Cybersec_DIO
Projeto prático de cibersegurança com Kali Linux, Medusa e Metasploitable 2 (VirtualBox em rede host-only). Simulação documentada de ataques de força bruta em FTP, formulário web (DVWA) e password spraying em SMB com enumeração de usuários, incluindo wordlists, comandos, validação de acessos e medidas de mitigação.
## 1. Configuração do Ambiente (VirtualBox)
| VM                   | Função                                    | Interface de Rede                | Exemplo de IP   |
| :------------------- | :---------------------------------------- | :------------------------------- | :-------------- |
| **Kali Linux**       | Atacante (`medusa`, `nmap`, `enum4linux`) | *Host-Only Adapter* (`vboxnet0`) | `192.168.56.102` |
| **Metasploitable 2** | Alvo (FTP, DVWA e SMB)                    | *Host-Only Adapter* (`vboxnet0`) | `192.168.56.103` |

### Passos no VirtualBox
1. Acesse **Ferramentas → Rede → Redes Exclusivas de Hospedeiro (Host-Only)** e confirme a sub-rede `192.168.56.0/24`.
2. Em **ambas as VMs**, configure o **Adaptador 1** como **Placa em modo exclusivo de hospedeiro (Host-Only)**.
3. Valide a conectividade a partir do Kali Linux:
Vá em Ferramentas → Rede → Redes Exclusivas de Hospedeiro (Host-Only) e confirme a rede 192.168.56.0/24 (com DHCP ativo ou IP estático).
Nas configurações de ambas as VMs, defina o Adaptador 1 como Placa em modo exclusivo de hospedeiro (Host-Only).

```bash
ifconfig
```

#### Resultado Kalinux

<img width="1732" height="630" alt="image" src="https://github.com/user-attachments/assets/4e10ba98-ce84-439a-aa1f-a07913397601" />

#### Resultado Metasploitable2

<img width="721" height="317" alt="image" src="https://github.com/user-attachments/assets/88b5aa32-f981-4485-adfb-d30de81b8eb7" />

## 2. Reconhecimento

#### Mapeamento de serviços ativos

```bash
nmap -sV 192.168.56.103
```
<img width="937" height="630" alt="image" src="https://github.com/user-attachments/assets/96d09124-ce67-4fbd-87a1-63c5dae5b2f0" />
Portas alvos identificadas: 21/ftp (vsFTPd 2.3.4), 80/http (Apache), 139/445 (Samba smbd).
#### Criando Wordlist
```bash
mkdir -p ~/dio-medusa-lab/wordlists
cd ~/dio-medusa-lab

cat << 'EOF' > wordlists/users.txt
admin
root
msfadmin
user
service
postgres
guest
test
EOF

cat << 'EOF' > wordlists/passwords.txt
123456
password
admin
msfadmin
service
toor
qwerty
letmein
EOF
```
