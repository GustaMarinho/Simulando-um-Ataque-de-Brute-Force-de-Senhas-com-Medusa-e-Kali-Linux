# SIMULANDO UM ATAQUE DE BRUTE FORCE DE SENHAS COM MEDUSA E KALI LINUX

## Objetivo


O projeto tem como objetivo invadir sistemas por meio de brute force usando a ferramenta medusa, além de outras ferramentas adicionais. 

### Habilidades desenvolvidas 
[Bullet Points - Remove this afterwards]

- Varreduras de portas com Nmap.
- Uso de wordlists para comprometer sistemas com medusa.
- Detecção de vulnerabilidades em sistemas de login e senhas.

### Tools Used
[Bullet Points - Remove this afterwards]

- Medusa
- Nmap
- Kali linux
- Metaspoitable2 

## Passos
1. Para começar um ataque, devemos primeiramente descobrir o IP do nosso alvo. podemos dar um "ifconfig" em uma máquina preparada para isso. No meu caso é o metaspoitable. Mas também conseguimos descobrir o IP do alvo usando o nmap junto com a rede em que esse alvo essa. Exemplo: 192.168.10.0/24

<img width="717" height="394" alt="step1 descobrir ip" src="https://github.com/user-attachments/assets/37d02352-fc55-422e-9293-8fe06e50768d" />

2. Após isso, devemos fazer uma varredura de portas, afim de encontrar portas abertas e encontrar vulnerabilidades a ser exploradas

<img width="1027" height="567" alt="step 2 varredura de portas" src="https://github.com/user-attachments/assets/ed252730-b275-4168-8642-dda716038a3d" />

3. Percebi que a porta ftp estava aberta, então tentei login, mas não tenho a senha e o usuário para fazer o login. É aqui que vamos usar a medusa, iremos usar wordlists para ela puxar os usuários e as senhas para achar a combinação certa

<img width="1026" height="567" alt="step 3 tentar logar no ftp" src="https://github.com/user-attachments/assets/fff7a3e9-e1cd-4683-93e1-9a9ce311bbc4" />



