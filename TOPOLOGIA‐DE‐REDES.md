# Introdução

## 



**Neste documento, registro o projeto de simulação de rede realizado no âmbito da disciplina de Redes de Computadores I, do curso de Ciência da Computação do Instituto Federal do Maranhão. Sob a orientação do professor Paulo Henrique, o objetivo principal foi proporcionar aos alunos uma experiência prática na configuração e administração de uma rede de computadores. Para isso, foi escolhida a ferramenta Cisco Packet Tracer, que possibilitou a aplicação dos conceitos aprendidos em sala de aula.**

**A rede simulada foi composta por três redes, cada uma com uma classe de endereço IP diferente: classe A, classe B e classe C. Cada rede foi configurada com um número de computadores, portas de entrada e saída, e outros dispositivos de rede, como roteadores e switches.**

**Para realizar a configuração da rede, os alunos seguiram as instruções do professor Paulo Henrique. Os principais conceitos abordados foram:**

* **Endereços IP e máscaras de sub-rede:** os alunos aprenderam a atribuir endereços IP e máscaras de sub-rede aos dispositivos de rede, de acordo com as classes de endereço IP.
* **Configurações de interface:** os alunos aprenderam a configurar as interfaces de rede dos dispositivos, incluindo o modo de operação, o protocolo de encapsulamento e a velocidade.
* **Encaminhamento:** os alunos aprenderam a configurar o encaminhamento de pacotes de dados entre as redes, utilizando roteadores.

**Após a configuração da rede, os alunos realizaram testes de conectividade para verificar se a rede estava funcionando corretamente. Os testes incluíram ping, traceroute e telnet.**

**O projeto de simulação de rede foi um sucesso, pois permitiu aos alunos aplicar os conceitos aprendidos em sala de aula de forma prática. Os alunos demonstraram domínio dos conceitos abordados, e puderam vivenciar a experiência de configurar e administrar uma rede de computadores.**

**
![image](https://github.com/Faymer/TOPOLOGIA-DE-REDES-/assets/101368954/30b6a553-d8cc-4e33-b14b-2ba7d1e1197f)
**

**Algumas das principais contribuições do projeto foram:**

* **Ele proporcionou aos alunos uma experiência prática na configuração e administração de redes de computadores.**
* **Ele ajudou os alunos a compreender os conceitos aprendidos em sala de aula de forma mais profunda.**
* **Ele despertou o interesse dos alunos por redes de computadores.**

**Recomenda-se que projetos de simulação de rede sejam realizados em outras disciplinas de redes de computadores, pois eles são uma excelente forma de complementar o aprendizado teórico.**

## Endereços IP e máscaras de sub-rede

Os endereços IP e máscaras de sub-rede serão atribuídos aos dispositivos de rede, de acordo com as classes de endereço IP. Os endereços IP e máscaras de sub-rede serão configurados manualmente, utilizando a interface de configuração dos dispositivos.

## Configurações de interface

As interfaces de rede dos dispositivos serão configuradas com o modo de operação, o protocolo de encapsulamento e a velocidade. O modo de operação será configurado como "Access" para os computadores, e como "Router" para os roteadores. O protocolo de encapsulamento será configurado como "IP" para todas as interfaces. A velocidade será configurada de acordo com as especificações dos dispositivos.

## Encaminhamento

O encaminhamento de pacotes de dados entre as redes será configurado utilizando os roteadores. Os roteadores serão configurados com as rotas necessárias para encaminhar os pacotes de dados para os destinos corretos.

## Testes de conectividade

Após a configuração da rede, serão realizados testes de conectividade para verificar se a rede está funcionando corretamente. Os testes inclurão ping, traceroute e telnet.

### Ping

O comando ping será utilizado para verificar se os computadores na rede podem se comunicar entre si.


Respostas às perguntas:

1. Quais os equipamentos necessários?

Os equipamentos necessários para montar a rede da Empresa EHNOS são os seguintes:

Roteador: Um roteador é necessário para conectar a rede local à Internet. O roteador deve ter pelo menos quatro portas Ethernet para conectar os computadores da rede local.
Switch: Um switch é necessário para conectar os computadores da rede local entre si. O switch deve ter pelo menos quatro portas Ethernet.
Cabo de rede: O cabo de rede é usado para conectar os dispositivos de rede. O cabo de rede deve ser Cat5e ou superior para garantir um bom desempenho.
Cabo de rede para Wi-Fi: O cabo de rede para Wi-Fi é usado para conectar os roteadores Wi-Fi à rede local.
Com os dados fornecidos na imagem, os equipamentos necessários para a rede da Empresa EHNOS são os seguintes:

1 roteador: O roteador deve ser configurado com a configuração DHCP para fornecer endereços IP automáticos aos computadores da rede local.
1 switch: O switch deve ser conectado ao roteador e aos computadores da rede local.
2 cabos de rede: Um cabo de rede deve ser usado para conectar o roteador ao switch. O outro cabo de rede deve ser usado para conectar o switch a um computador da rede local.
2 cabos de rede para Wi-Fi: Um cabo de rede para Wi-Fi deve ser usado para conectar cada roteador Wi-Fi ao switch.
2. Qual o tipo de cabo que deve ser usado para este tipo de rede?

O tipo de cabo que deve ser usado para este tipo de rede é o cabo de rede Cat5e ou superior. O cabo de rede Cat5e é o padrão mais comum para redes locais e oferece um bom desempenho para transferência de dados.

3. Qual sistema operacional as máquinas utilizarão?

O sistema operacional das máquinas é irrelevante para a configuração da rede. No entanto, é importante que todas as máquinas utilizem o mesmo sistema operacional para facilitar a administração da rede.

4. Qual a configuração de rede que cada máquina deve possuir?

A configuração de rede que cada máquina deve possuir é a seguinte:

Endereço IP: O endereço IP deve ser configurado manualmente ou automaticamente pelo roteador.
Máscara de sub-rede: A máscara de sub-rede deve ser configurada de acordo com a rede local.
Gateway padrão: O gateway padrão deve ser o endereço IP do roteador.
DNS: Os servidores DNS devem ser configurados para que os computadores possam acessar a Internet.
Com os dados fornecidos na imagem, a configuração de rede para os computadores da rede da Empresa EHNOS é a seguinte:

Endereço IP: Os endereços IP devem ser configurados no intervalo de endereços IP da rede local.
Máscara de sub-rede: A máscara de sub-rede deve ser 255.255.255.0.
Gateway padrão: O gateway padrão deve ser o endereço IP do roteador.
DNS: Os servidores DNS devem ser configurados de acordo com as preferências do proprietário da empresa.
Observações:

Para garantir uma boa performance da rede, é recomendado que o roteador e o switch sejam compatíveis com a tecnologia Gigabit Ethernet.
Para garantir a segurança da rede, é recomendado que seja configurado um firewall para controlar o tráfego de entrada e saída da rede.
Resultados dos testes de ping:

Após a conclusão da configuração da rede, os testes de ping devem ser realizados para verificar se a rede está funcionando corretamente. Os testes de ping devem ser realizados entre todos os computadores da rede.



Entre computadores na mesma rede: Todos os testes de ping devem retornar "Resposta".
Entre computadores em redes diferentes: Todos os testes de ping devem retornar "Resposta".
Se algum dos testes de ping retornar "Tempo Esgotado", significa que há um problema na configuração da rede.
