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

4. Colocando nosso comando para iniciar o ataque ele acha o usuário e a senha que ambos são msfadmin. Mas o que cada parâmetro desse comando faz? o -h indica nosso host alvo, o -U indica a wordlist de usuários que iremos utilizar (caso utilizássemos -u significa que o usuário estava encontrado e o medusa tentaria as senhas apenas com o user que a gente disponibilizou) mesma coisa com o -P, a diferença é que ele indica a wordlist de senhas. E por fim, o -M que indica o serviço que iremos explorar.

<img width="1021" height="575" alt="step 4 fazer o ataque de força bruta e descobrir a senha" src="https://github.com/user-attachments/assets/aa176a6a-30b7-4c64-bded-16530456e171" />

5. Após esses passos, conseguimos ter acesso ao serviço ftp

<img width="1027" height="571" alt="step 5 ter acesso ao serviço" src="https://github.com/user-attachments/assets/f4a38049-d0db-4194-a9d4-732080184fa9" />

## Invadindo um sistema web

Agora iremos invadir um sistema web em uma página de login por meuo do Damn Vulnerable Web Application (DVWA)

1. A interface do nosso alvo é assim:

<img width="1366" height="656" alt="invadindo um sistema web" src="https://github.com/user-attachments/assets/b6869244-d682-42af-89f9-4f3620ff42f9" />

2. Mas como essa página funciona? Ao inspecionar essa página, vemos que ao colocar um usuário e uma senha incorreta o servidor nos retorna uma mensagem de erro (ela é importante futuramente)

<img width="1362" height="656" alt="invadindo sistema web entender funcionamento" src="https://github.com/user-attachments/assets/fb7a1163-5446-442c-87d5-a841b743f808" />

3. O comando utilizado foi medusa -h 192.168.1.16 -U users.txt -P pass.txt -M http -m PAGE:"/dvwa/login.php" -m FORM:"username=^USER^&password=^PASS^&Login=Login" -m FAIL="Login failed" -t 6. Nele, a flag -h define o IP da máquina alvo, enquanto -U e -P apontam, respectivamente, para as wordlists de usuários e senhas que serão testadas. A opção -M http indica ao Medusa que o módulo de ataque utilizado será o de formulários web, já que o alvo é a tela de login do DVWA.

Dentro desse módulo, o parâmetro -m PAGE especifica o caminho da página de login (/dvwa/login.php), e o -m FORM reproduz exatamente a estrutura dos dados enviados pelo formulário, substituindo os campos de usuário e senha pelos marcadores ^USER^ e ^PASS^, que o Medusa preenche automaticamente a cada tentativa com os valores das wordlists. Já o -m FAIL define o texto de referência usado para identificar uma tentativa de login mal-sucedida — nesse caso, a string "Login failed", que aparece na resposta sempre que a combinação de usuário e senha está incorreta. Por fim, a flag -t 6 define o número de threads simultâneas, controlando quantas tentativas de login são feitas em paralelo para acelerar o processo de força bruta.

Dessa forma, o Medusa testa sistematicamente cada combinação possível entre as listas de usuários e senhas, enviando-as ao formulário do DVWA e verificando a resposta do servidor: enquanto a mensagem "Login failed" continuar presente, a ferramenta segue tentando; quando essa mensagem deixar de aparecer, isso indica que uma combinação válida de credenciais foi encontrada.

<img width="844" height="91" alt="invadindo sistema web codigo" src="https://github.com/user-attachments/assets/d3ca16ca-b85f-482a-9ebd-a043b480e726" />

4.A comando nos retorna as respostas de forma rápida, mostrando várias tentativas e vários "SUCESS" iremos tentar cada um deles para validar na tela de login

<img width="1026" height="534" alt="invadindo sistema web achando credenciais" src="https://github.com/user-attachments/assets/61a74394-c10b-4ae7-894b-78b729b1e9b9" />

5. Após colocar o usuário "admin" e a senha "password" conseguimos logar no sistema

<img width="1356" height="655" alt="inavidindo sistema web sucesso" src="https://github.com/user-attachments/assets/cf811d3c-5ae4-4b84-8be9-6623aa2b2b7f" />

## Considerações finais

Após esses testes, fica claro para nós que usar senhas fortes é essencial para a segurança dos sistemas. Usar senhas complexas com caracteres especiais, letras maiúsculas e minúsculas e usar MFA nos previne de um ataque de brute force

Além disso, desativar portas que não estão sendo usadas, mudar a porta padrão e setar um IP de uma máquina para que apenas ela possa acessar aquele serviço, nos dá uma segurança extra.

E se a porta não puder ser desativada? é importante que deixemos todos os serviços que rodam nelas atualizados e fazer verificações de tempos em tempos para que tenhamos certeza de que nenhum serviço esteja desatualizado. podemos verificar se algum serviço tem uma vulnerabilidade tem alguma vulnerabilidade conhecida com uma simples pesquisa na internet.

Obrigado!


