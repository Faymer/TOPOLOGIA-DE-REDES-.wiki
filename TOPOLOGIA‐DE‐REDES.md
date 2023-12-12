<div align="center">
<div style="display: flex;">
  <img height="200" src="https://noticiasconcursos.com.br/wp-content/uploads/2018/09/ifma.jpg" alt="Logo do IFMA" />
  <table>
    <tr><td>Instituto Federal de Educação, Ciência e Tecnologia do Maranhão</td></tr>
    <tr><td>Curso: Ciência da Computação</td></tr>
    <tr><td>Turma: BCC-VI</td></tr>
    <tr><td>Disciplina: Redes de Computadores I</td></tr>
    <tr><td>Professor: <a href="https://github.com/agenteph">Paulo Henrique S. Barbosa</a></td></tr>
    <tr><td>Aluno: Faymerson Alves de Sousa </td></tr>
  </table>
</div>
</div>

# Introdução

Neste documento, registro o projeto de simulação de rede realizado no âmbito da disciplina de Redes de Computadores I, do curso de Ciência da Computação do Instituto Federal do Maranhão. Sob a orientação do professor Paulo Henrique, o objetivo principal foi proporcionar aos alunos uma experiência prática na configuração e administração de uma rede de computadores. Para isso, foi escolhida a ferramenta Cisco Packet Tracer, que possibilitou a aplicação dos conceitos aprendidos em sala de aula.

A rede simulada foi composta por três redes, cada uma com uma classe de endereço IP diferente: classe A, classe B e classe C. Cada rede foi configurada com um número de computadores, portas de entrada e saída, e outros dispositivos de rede, como roteadores e switches.

Para realizar a configuração da rede, os alunos seguiram as instruções do professor Paulo Henrique. Os principais conceitos abordados foram:

*   Endereços IP e máscaras de sub-rede: os alunos aprenderam a atribuir endereços IP e máscaras de sub-rede aos dispositivos de rede, de acordo com as classes de endereço IP.
 * Configurações de interface: os alunos aprenderam a configurar as interfaces de rede dos dispositivos, incluindo o modo de operação e a velocidade.
*  Encaminhamento: os alunos aprenderam a configurar o encaminhamento de pacotes de dados entre as redes, utilizando roteadores.
* Após a configuração da rede, os alunos realizaram testes de conectividade para verificar se a rede estava funcionando corretamente. Os testes incluíram ping.


# Questão 1

Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam conectados em rede com internet. Diante de problema, contratou você que é o responsável por tecnologia para organizar e montar toda a rede! 

O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a você o que é preciso para que ele possa montar toda a rede e também confirmou que quer todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede rápida para transferir muitos arquivos.

Notas importantes que devem ser tomadas:
- Quais os equipamentos necessários?
- Qual o tipo de cabo que deve ser usado para este tipo de rede?
- Qual sistema operacional as máquinas utilizarão?
- Qual a configuração de rede que cada máquina deve possuir?

Tome nota:
1. A rede deverá ter endereços LAN das três classes: 
  - Rede 1: 10 computadores de classe A; 
  - Rede 2: 10 computadores de classe B; 
  - Rede 3: 5 computadores de classe C.
2. Interligar as redes com 2 HUB's e 3 Switch's;
3. Realizar os testes de Ping entre todos os computadores e descrever os resultados (Resposta ou Tempo Esgotado);
4. Entre em modo simulação, realize os testes de Ping entre todos os computadores e descrever os resultados.

## Infraestrutura da Rede

- 25 PCs Windows com uma placa de rede para conexão Fast Ethernet (PT-HOST-NM-1CFE).
- 3 Servidores DHCP com no mínimo 10 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE) ou capacidade para expasão da mesma.
- 3 Switches com no mínimo 10 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE) ou capacidade para expasão da mesma.
- 2 Hubs com no mínimo 4 portas para conexão Fast Ethernet (PT-REPEATER-NM-1CfE)ou capacidade para expansão da mesma.
- 1 Roteador com no mínimo três placas de rede para conexão Fast Ethernet ( PT-ROUTER-NM-1CGE) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FGE).

## Configuração dos Dispositivos

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/8d548e6e-e061-4916-a5be-298d6f67d843)


todas redes receberam ip dinamico de servidores DHCP.

Os computadores na rede de classe A foram configurados para a rede 10.0.0.0/8.

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/c134cb4b-1bad-4cc6-9942-1010243280f4)

Os computadores na rede de classe B foram configurados para a rede 172.16.0.1/16.

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/8a2472d2-1af5-4f9f-975f-57070b80e9e3)


Os computadores na rede de classe C foram configurados para a rede 192.168.0.0/24.

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/4b4e77a8-2c55-4094-9cff-1e0dff03e61e)


Para conectar as três redes foi utilizado um roteador, o qual vai funcionar como o gateway. Cada rede se conecta ao roteador em uma porta, de acordo com a seguinte configuração.

- Configuração do roteador para a rede de classe A

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/28814476-3bdd-499d-a9d3-0897cad5d3bc)


- Configuração do roteador para a rede de classe B

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/2b17a261-7849-4478-a9eb-4556e3481c35)

- Configuração do roteador para a rede de classe C

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/95b06e0f-ddc8-4609-9b2b-54b98b1baa01)



## Testes e Validação

O famoso comando ping foi utilizado para testar a comunicação entre os computadores da rede assim como o modo de simulação do próprio Packet Tracer. A realização desses testes deu-se utilizando a máquina 10.0.0.1 para os computadores das redes de classe A, B e C. Os resultados desses teste são mostrados abaixo:

- Resultado do ping nos computadores da rede de classe A

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/b9be0b79-54e7-4d4e-b14a-8a0d599bab16)


- Resultado do ping nos computadores da rede de classe A para classe B

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/eaa361a0-d0b8-4894-a69a-45b1eb905843)


- Resultado do ping nos computadores da rede de classe A para classe C

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/5f90dd18-7073-439c-9d8b-bf18625373e5)





- Resultado do ping nos computadores da rede de classe B

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/c67680f7-bc42-4d18-82ca-9f0467287bb7)


- Resultado do ping nos computadores da rede de classe B para classe A

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/e3e29671-bd97-43d8-b9c2-c98e9635b053)

- Resultado do ping nos computadores da rede de classe B para classe C

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/34ca8d87-1728-4ac3-acc6-484fde70706f)


- Resultado do ping nos computadores da rede de classe C

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/4258bc98-3055-415d-9c8d-57d228653286)


- Resultado do ping nos computadores da rede de classe C para classe A

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/297f8e13-d0b2-466c-a4a9-93279bbf9a79)


- Resultado do ping nos computadores da rede de classe C para classe B

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/077618c2-dede-42ea-a43d-c9f7d505f1d7)



#### No modo simulação do Packet Tracer: <br>


![Vídeo sem título ‐ Feito com o Clipchamp](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/9dc87306-18dd-4129-a4fa-cd51b3f2b14b)







# Questão 2

Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem filiais! E novamente o proprietário quer contar com você para ampliar a rede!!!

A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.

Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio.

Tome nota:

- Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores WiFi.
- Dos 20 computadores, 15 são computadores e 5 são por Wifi (notebooks).
- Dos 20 computadores, 15 com IP Classe A, e 5 com WiFi classe B.
- Realizar os testes de Ping entre todos os novos computadores e descrever os resultados (Resposta ou Tempo Esgotado).
- Entre em modo simulação, realize os testes de Ping entre todos os novos computadores e descrever os resultados.

## Requisitos da Rede

- 15 PCs Windows com uma placa de rede para conexão Fast Ethernet (PT-HOST-NM-1CFE).
- 5 notebooks Windows com uma placa de rede sem fio (Wi-Fi).
- 1 Switch com no mínimo 17 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE).
- 2 Wireless Router.
- 1 Servidor DHCP e FTP.

O padrão dos dispositivos atuais é Gigabit, porém iremos trabalhar com o padrão fornecido pela Cisco, mas isso acontecerá somente na simulação. Pois para uma comunicação mais veloz deve se usar Gigabit.

## Configuração dos Dispositivos



## wireless
![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/fabba74d-a306-4f3a-9220-03d783f4c5a7)

A fim de interligar as duas redes, foi utilizado o gateway. Seguindo a configuração a seguir: Porta de entrada classe A do prédio 2:

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/1f182421-6efa-4834-84b8-f665da6cc675)

Rede entre os gateways, gateway prédio 2:

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/7edb0034-fd63-4f29-bc51-07c4c93b1867)

Tabela Rip do Gateway do prédio 2:

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/a5bfdd64-ea81-4508-9968-4bf16a3a7e59)

Porta de entrada classe A prédio 1:

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/af4dc185-6c32-42ed-892d-5de53cba175a)

Portal classe B prédio 1:

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/610f0f62-db2f-4584-b00b-0b6c521c430b)

Portal classe c prédio 1:

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/27f1470a-6ba0-4b34-b016-01244168fce2)

Rede entre os gateways, gateway prédio 1:

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/1267e56c-8d5d-4d17-a335-88e023efb0fb)

Tabela RIP gateway prédio 1:

![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/6eeb2742-7877-46b6-a8a9-81f4f421d1d7)

## Testes e Validação
Assim como na primeira parte deste projeto o comando ping foi utilizado para testar a comunicação entre os computadores assim como o modo de simulação do próprio Packet Tracer. Foi utilizado o laptop 130.50.0.101 do prédio 2 para testar a conexão com as máquinas do prédio de diferentes redes e com uma máquina do prédio 2. Os resultados desses testes são mostrados abaixo:



