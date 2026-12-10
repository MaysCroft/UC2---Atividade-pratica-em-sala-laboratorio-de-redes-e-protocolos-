# UC2 - Atividade prática em sala laboratório de redes e protocolos

Aluno: Maycon Siqueira </br>
Curso: Pós técnico em cibersegurança </br>
Instrutor: Fred Martins </br>

## Cenário 1 - Rede com duas máquinas
Monte uma rede local contendo apenas dois computadores conectados entre si. <br>

*Requisitos:*
- Utilizar dois computadores.
- Estabelecer a conexão física entre eles.
- Configurar endereços IPv4 na mesma rede.
- Verificar a comunicação entre os computadores utilizando o comando ping. <br>

*Justificativa:* explique qual tipo de conexão foi utilizado e por que ele atende à necessidade de
comunicação entre apenas dois dispositivos.

<img width="320" height="128" alt="cen 1" src="https://github.com/user-attachments/assets/2ab3c59d-0f0b-40c5-915a-ef5aea232f8f" />

<img width="696" height="287" alt="cen 1 config" src="https://github.com/user-attachments/assets/dd16b28d-7309-42b3-8309-fadbb7aec144" />

<img width="697" height="286" alt="cen 1 config1" src="https://github.com/user-attachments/assets/c60aab27-7a56-412e-8866-02921c5e3c47" />

<img width="695" height="323" alt="cen 1 teste ping 1" src="https://github.com/user-attachments/assets/24f0af1b-7cf4-4a6f-bbd1-6cb9e456e974" />

<img width="698" height="322" alt="cen 1 teste ping 2" src="https://github.com/user-attachments/assets/04aa9f65-cebc-4843-8d5c-ec804819179b" />


## Cenário 2 – Rede com seis máquinas utilizando apenas wireless
Monte uma rede local com seis computadores conectados exclusivamente por comunicação sem fio. <br>

*Requisitos:*
- Utilizar seis computadores.
- Utilizar um Access Point ou roteador wireless.
- Não utilizar cabos de rede para conectar os computadores.
- Configurar o acesso à rede wireless.
- Garantir que todos os computadores estejam na mesma rede IP.
- Testar a comunicação entre os dispositivos.<br>

*Justificativa:* explique por que a solução wireless é adequada para esse cenário e quais são suas vantagens
e limitações em comparação com uma rede cabeada.

<img width="519" height="445" alt="cen 2" src="https://github.com/user-attachments/assets/bc21e1fe-f000-4816-af12-9c3acc667890" />

<img width="697" height="758" alt="cen 2 config pc" src="https://github.com/user-attachments/assets/25a7bc93-4a27-446e-9b15-9dee80c35946" />

<img width="820" height="326" alt="cen 2 config wifi" src="https://github.com/user-attachments/assets/d29e8cd3-0d02-4ad9-8c3e-7a782be2815b" />

<img width="1121" height="455" alt="cen 2 connect" src="https://github.com/user-attachments/assets/13369b1f-4149-4d33-8573-95387e2b5e3f" />

<img width="691" height="895" alt="cen 2 teste" src="https://github.com/user-attachments/assets/d1b1b950-bfd4-4391-b4c3-405315b5af3b" />


## Cenário 3 – Rede com seis ou mais máquinas utilizando switch
Monte uma rede local com pelo menos seis computadores conectados por meio de um switch. <br>

*Requisitos:*
- Utilizar pelo menos seis computadores.
- Utilizar um switch como equipamento central de conexão.
- Conectar os computadores ao switch por meio de cabos.
- Configurar os endereços IPv4.
- Verificar a comunicação entre os dispositivos.<br>

*Justificativa:* explique a função do switch e por que ele é uma boa escolha para conectar vários
computadores em uma rede local.

<img width="561" height="354" alt="cen 3" src="https://github.com/user-attachments/assets/44f404a6-9004-4f59-a001-23dab8bf91af" />

<img width="579" height="375" alt="cen 3 teste" src="https://github.com/user-attachments/assets/2ebe1d45-4e7b-4256-a4a6-ea0bf3cd61fc" />

## Cenário 4 – Rede com HUB e wireless
Monte uma rede local utilizando um HUB para conectar dispositivos cabeados e um Access Point para
disponibilizar conexões wireless. <br>

*Requisitos:*
- Utilizar pelo menos seis computadores.
- Utilizar um HUB.
- Utilizar um Access Point conectado ao HUB.
- Conectar parte dos computadores por cabo ao HUB.
- Conectar os demais computadores por wireless ao Access Point.
- Configurar os endereços IPv4 na mesma rede.
- Testar a comunicação entre os dispositivos cabeados e wireless. <br>

*Justificativa:* explique como os dispositivos cabeados e wireless conseguem se comunicar nessa topologia.
Apresente também as limitações do HUB nesse tipo de infraestrutura.

<img width="545" height="326" alt="cen 4" src="https://github.com/user-attachments/assets/310f2521-8447-4a05-b2c7-b34fb6bdc5d6" />

<img width="620" height="610" alt="cen 4 teste ping" src="https://github.com/user-attachments/assets/f31f71c2-8fc3-4416-be00-7887d3e0f68f" />


## Cenário 5 – Expansão de rede utilizando apenas HUB
Uma empresa possui uma rede local e precisa ampliar a quantidade de dispositivos conectados, mantendo
o uso de HUBs. <br>

*Requisitos:*
- Montar uma rede inicial com pelo menos quatro computadores conectados a um HUB.
- Demonstrar a expansão da rede utilizando um segundo HUB.
- Conectar os dois HUBs de maneira adequada.
- Adicionar pelo menos quatro novos computadores.
- Manter todos os dispositivos na mesma rede IP.
- Testar a comunicação entre computadores conectados a HUBs diferentes. <br>

*Justificativa:* explique como a expansão foi realizada e quais limitações devem ser consideradas ao utilizar
HUBs para ampliar uma rede.

<img width="542" height="366" alt="cen 5" src="https://github.com/user-attachments/assets/0ab4986f-8dec-477c-9359-c9a1e3d98f18" />


## Cenário 6 – Expansão de rede utilizando apenas switch
Uma empresa possui uma rede local e precisa ampliar sua infraestrutura para atender a novos
computadores. <br>

*Requisitos:*
- Montar uma rede inicial com pelo menos quatro computadores conectados a um switch.
- Demonstrar a expansão utilizando um segundo switch.
- Interligar os switches.
- Adicionar pelo menos quatro novos computadores.
- Manter todos os dispositivos na mesma rede IP.
- Testar a comunicação entre computadores conectados a switches diferentes. <br>

*Justificativa:* explique como a expansão foi realizada e quais vantagens o switch apresenta em relação ao
HUB nesse cenário.


## Cenário 7 – Montagem e configuração de servidor DHCP
Monte uma rede local com um servidor DHCP responsável por distribuir automaticamente as
configurações IP dos computadores. <br>

*Requisitos:*
- Utilizar pelo menos quatro computadores.
- Utilizar um switch.
- Adicionar um servidor à rede.
- Configurar um endereço IP fixo no servidor.
- Habilitar e configurar o serviço DHCP.
- Definir um intervalo de endereços IP para distribuição.
- Configurar os computadores para obter endereço IP automaticamente.
- Verificar se os computadores receberam as configurações corretamente.
- Testar a comunicação entre os dispositivos. <br>

*Justificativa:* explique a finalidade do DHCP e por que a distribuição automática de endereços IP facilita a
administração de uma rede.

## Cenário 8 – Montagem e configuração de servidor HTTP
Monte uma rede local contendo um servidor HTTP responsável por disponibilizar uma página web aos
computadores da rede. <br>

*Requisitos:*
- Utilizar pelo menos quatro computadores.
- Utilizar um switch.
- Adicionar um servidor à rede.
- Configurar um endereço IP fixo no servidor.
- Habilitar o serviço HTTP.
- Personalizar o conteúdo da página inicial, identificando a empresa ou o serviço disponibilizado.
- Acessar a página web a partir dos computadores utilizando o navegador do Packet Tracer. <br>

*Justificativa:* explique a finalidade do serviço HTTP e como ele permite disponibilizar informações aos
usuários da rede.

## Cenário 9 – Montagem e configuração de servidor DNS
Monte uma rede local contendo um servidor DNS responsável por resolver nomes de domínio para
endereços IP. <br>

*Requisitos:*
- Utilizar pelo menos quatro computadores.
- Utilizar um switch.
- Adicionar um servidor à rede.
- Configurar um endereço IP fixo no servidor.
- Habilitar o serviço DNS.
- Criar pelo menos dois registros de nomes associados a endereços IP.
- Configurar os computadores para utilizar o servidor DNS.
- Testar a resolução dos nomes cadastrados. <br>

*Justificativa:* explique a finalidade do DNS e por que ele é importante para facilitar o acesso aos serviços de
rede.

---
