# Relatório - Laboratório 2 (Sessão 5)


# 1. Resumo
Neste laboratório eu conectei a rede de teste entre o visitante (10.10.10.2) e o servidor (10.10.10.1). Criei o 
usuário analista e troquei a autenticação SSH para usar uma chave Ed25519, em seguida modifiquei o 
arquivo de configuração do SSH para desativar a senha e impedir o login direto do adminitador root, 
permitindo apenas o analista. Por último, ativei a firewall UFW e adicionei a regra de limite (ufw limit 22/tcp) 
para bloquear tentativas repetidas de conexão.

# 2. Parte A - Montagem do Ambiente seguindo o documento PDF
## A1 e A2 - Criei a rede visitante, adicionei o usuário analista e fiz o primeiro acesso via SSH.
///Terminal:
root@ubuntu:~$ ip netns add visitante
root@ubuntu:~$ ip link add veth-casa type veth peer name veth-rua
root@ubuntu:~$ ip link set veth-rua netns visitante
root@ubuntu:~$ ip addr add 10.10.10.1/24 dev veth -casa
root@ubuntu:~$ ip link set veth-casa up
root@ubuntu:~$ ip netns exec visitante ip addr add 10.10.10.2/24 dev veth-rua
root@ubuntu:~$ ip netns exec visitante ip link set veth-rua up
root@ubuntu:~$ ip netns exec visitante ip link set lo up
root@ubuntu:~$ alias visitante="ip netns exec visitante"
root@ubuntu:~$ apt update && apt install -y openssh-server
root@ubuntu:~$ systemctl enable --now ssh
root@ubuntu:~$ useradd -m -s /bin/bash analista
root@ubuntu:~$ echo 'analista:[SENHA_OCULTADA]' | chpasswd
root@ubuntu:~$ visitante ssh analista@10.10.10.1
The authenticity of host '10.10.10.1 (10.10.10.1)' can't be established.
ED25519 key fingerprint is SHA256:9focEpgKE9IxDPbTqkkLpTDl3pfSatETbngaYN+j3ho.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.10.10.1' (ED25519) to the list of known hosts.
analista@10.10.10.1's password: 
analista@ubuntu:~$ whoami
analista
///

### Explicação:
criei o namespace visitante (10.10.10.2) conectado ao servidor (10.10.10.1), verifiquei que o serviço SSH estava ativo e criei a conta analista. No primeiro login, usando a senha (omitida no relatório por segurança), aceitei a impressão digital do servidor e confirmei quem eu era com o comando whoami.

## A3 - Configuração inicial do servidor SSH
///Terminal:
analista@ubuntu:~$ sshd -T | grep -E '^(passwordauthentication|permitrootlogin|maxauthtries)'
sshd: no hostkeys available -- exiting.
root@ubuntu:~$ sshd -T | grep -E '^(passwordauthentication|permitrootlogin|maxauthtries)'
maxauthtries 6
permitrootlogin yes
passwordauthentication yes
///

### Explicação:
como usuário normal (analista), o comando sshd -T não le as chaves privadas do servidor. Entao tive nessecidade de executar como root, vejo que, no início, o servidor permitia senha (PasswordAuthentication yes),permitia login direto de root e aceitava até seis tentativas de conexão.

# 3. Provas 1 a 6 ( no Terminal)
## Prova 1 - Geração do par de chaves Ed25519 e impressão digital (B1 e B2)
///Terminal:
root@ubuntu:~$ ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" -C "analista-lab2"
Generating public/private ed25519 key pair.
Your identification has been saved in /root/.ssh/id_ed25519
Your public key has been saved in /root/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:AxmPi3vCNMQqu8KdVX1R/KHFRBL45a4x7/KADikHQc8 analista-lab2
root@ubuntu:~$ ls -l ~/.ssh/id_ed25519*
-rw------- 1 root root 399 Nov 26 19:43 /root/.ssh/id_ed25519
-rw------- 1 root root 95 Nov 26 19:43 /root/.ssh/id_ed25519.pub
root@ubuntu:~$ cat ~/.ssh/id_ed25519.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFlyuwcy8IlPkoQBNAdCPPmWu6bryocFRLR6RrX2g/8P analista-lab2
root@ubuntu:~$ ssh-keygen -lf ~/.ssh/id_ed25519.pub
256 SHA256:AxmPi3vCNMQqu8KdVX1R/KHFRBL45a4x7/KADikHQc8 analista-lab2 (ED25519)
///

### Explicação:
gerei as chaves Ed25519 é a chave pública; a chave pública funciona no servidor. O ficheiro id_ed25519 é a chave privada; a chave privada fica guardada só no equipamento do analista e nunca no GitHub. As permissões restritas (-rw-------) impedem que outros utilizadores leiam a chave privada.

## Prova 2 - Instalação da chave (B3 e B4)
///Terminal:
root@ubuntu:~$ visitante ssh-copy-id -i ~/.ssh/id_ed25519.pub analista@10.10.10.1
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to 
install the new keys
analista@10.10.10.1's password: 
Number of key(s) added: 1
root@ubuntu:~$ visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 whoami
analista
root@ubuntu:~$ ls -la /home/analista/.ssh
total 12
drwx------ 2 analista analista 4096 Nov 26 19:44 .
drwxr-x--- 3 analista analista 4096 Nov 26 19:44 ..
-rw------- 1 analista analista 95 Nov 26 19:44 authorized_keys
///

### Explicação:
Copiei a chave pública para o servidor e entrei logo sem palavra-passe, a pasta .ssh tempermissão (drwx------). Só o dono ou seja analista pode mexer neles; se outro utilizador pudesse escrever ali, conseguia meter a própria chave e entrar na conta.

## Prova 3 – Regulamento (C1, C2 e C3)
///Terminal:
root@ubuntu:~$ cat > /etc/ssh/sshd_config.d/00-hardening.conf <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers analista
MaxAuthTries 3
LoginGraceTime 30
EOF
root@ubuntu:~$ sshd -t && echo "Regulamento sem erros"
Regulamento sem erros
root@ubuntu:~$ systemctl restart ssh
root@ubuntu:~$ sshd -T | grep -E 
'^(passwordauthentication|permitrootlogin|pubkeyauthentication|allowusers|maxauthtries|logingracetime
)'
passwordauthentication no
permitrootlogin no
pubkeyauthentication yes
allowusers analista
maxauthtries 3
logingracetime 30
///

### Explicação:
As regras que aplicei garante que: o root não entra por SSH (PermitRootLogin no); o acesso por palavra-passe (PasswordAuthentication no) só se entra por chave pública (PubkeyAuthentication yes); apenas o utilizador analista tem permissão (AllowUsers analista);

## Prova 4 - Testes e acesso autorizado (D1)
///Terminal:
root@ubuntu:~$ visitante ssh -o PubkeyAuthentication=no analista@10.10.10.1
analista@10.10.10.1: Permission denied (publickey).
root@ubuntu:~$ visitante ssh root@10.10.10.1
root@10.10.10.1: Permission denied (publickey).
root@ubuntu:~$ visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 whoami
analista
///

### Explicação:
A primeira tentativa, que não usou chave, foi recusada. A segunda tentativa, feita como root, também foi bloqueada. Só a conexão do analista, que usou a chave privada, deu certo. No final da mensagem aparece (publickey), isso indica que o servidor aceita apenas chave pública para se autenticar e rejeitou tudo o mais.

## Prova 5 - Configuração firewall UFW
///Terminal:
root@ubuntu:~$ ufw default deny incoming
Default incoming policy changed to 'deny'
root@ubuntu:~$ ufw default allow outgoing
Default outgoing policy changed to 'allow'
root@ubuntu:~$ ufw limit 22/tcp
Rule added
Rule added (v6)
root@ubuntu:~$ ufw enable
Firewall is active and enabled on system startup
root@ubuntu:~$ ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
To Action From
-- ------ ----
22/tcp LIMIT IN Anywhere
22/tcp (v6) LIMIT IN Anywhere (v6)
///

### Explicação:
Configurei a firewall para bloquear todas as entradas por defeito.

## Prova 6 - Teste de simulado (E3)
///Terminal:
root@ubuntu:~$ for i in 1 2 3 4 5 6 7 8
> do
> visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 true
> echo "tentativa $i"
> done
tentativa 1
tentativa 2
tentativa 3
tentativa 4
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 5
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 6
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 7
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 8
root@ubuntu:~$ dmesg | grep "UFW LIMIT" | tail -2
[ 2240.876113] [UFW LIMIT BLOCK] IN=veth -casa OUT= MAC=76:44:84:56:a1:b8:e6:a0:13:9e:39:36:08:00 
SRC=10.10.10.2 DST=10.10.10.1 LEN=60 TOS=0x10 PREC=0x00 TTL=64 ID=48418 DF PROTO=TCP SPT=56470 DPT=22 
WINDOW=64240 RES=0x00 SYN URGP=0 
[ 2240.885681] [UFW LIMIT BLOCK] IN=veth -casa OUT= MAC=76:44:84:56:a1:b8:e6:a0:13:9e:39:36:08:00 
SRC=10.10.10.2 DST=10.10.10.1 LEN=60 TOS=0x10 PREC=0x00 TTL=64 ID=7445 DF PROTO=TCP SPT=56482 DPT=22 
WINDOW=64240 RES=0x00 SYN URGP=0
///

### Explicação:
Quando fiz oito conexões seguidas, o UFW começou a recusar a partir da quinta tentativa, mostrando a mensagem “Connection refused”. Nos logs do sistema apareceu a mensagem [UFW LIMIT BLOCK] com o IP de origem SRC=10.10.10.2 (o visitante) tentando acessar a porta do servidor 10.10.10.1.

# 4. Reflexão (Parte F)
## 1. Porque é que uma palavra-passe no SSH é mais arriscada do que um par de chaves?
A palavra-passe pode ser descoberta por tentativas automáticas de força bruta ou pode ser reutilizada em 
outros serviços, e ainda é enviada durante a autenticação. A chave SSH, usa segurança mais longa e forte que 
não pode ser adivinhada por tentativa e erro.

## 2. Qual das duas chaves pode ser partilhada, e qual nunca pode sair do portátil? Porquê?
A chave pública (id_ed25519.pub) pode ser partilhada e copiada para os servidores, porque serve apenas como “fechadura” para verificar a identidade. A chave privada (*id_ed25519*) nunca pode ser partilhada, pois é a chave privada que prova quem somos e abre o acesso dos nossos servidores.
OBS: quem tem a chave privada consegue entrar no servidor.

## 3. Porque é que testámos a entrada com a chave (B4) antes de desligar a palavra-passe (C1)?
Primeiro confirmámos que o acesso por chave estava a funcionar bem. Se desligássemos a palavra-passe antes de testar a chave e houvesse algum erro nas permissões ou na cópia, ficariamos trancados fora do servidor sem conseguir entrar remotamente.

## 4. O que acontece se um atacante roubar o portátil do analista? O que deveria o administrador fazer no servidor?
Se o portátil for roubado, o atacante pode tentar usar a chave privada guardada nele para entrar no servidor. O administrador deve apagar imediatamente a linha da chave pública do servidor e gerar um novo chave com mais Segurança
