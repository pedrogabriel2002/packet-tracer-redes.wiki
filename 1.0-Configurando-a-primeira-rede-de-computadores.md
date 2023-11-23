# Configurando a primeira rede

Nesta seção, abordaremos a seleção dos dispositivos essenciais para a construção e configuração da rede, incluindo computadores e equipamentos de conexão.

## Especificações da primeira rede

Para estabelecer a primeira rede de computadores, utilizaremos um total de 25 computadores. A estrutura da rede será distribuída em três classes de endereçamento LAN:

- Rede 1: 1-10 computadores (Classe A);
- Rede 2: 2-10 computadores (Classe B);
- Rede 3: 3-5 computadores (Classe C);

Para interconectar essas redes, serão utilizados:

- 2 HUBs;
- 3 Switches;

## Rede 1

Na primeira rede Classe A, serão utilizados 10 computadores, onde 5 deles estarão conectados a um Switch, enquanto os outros 5 restantes serão ligados a um HUB específico. Os endereços IP atribuídos aos computadores serão os seguintes:

- Intervalo de IPs: 10.0.0.10 a 10.0.0.19

O Gateway para essa rede será:

- IP do Gateway: 10.0.0.1

![image](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/0da3ef74-bfb6-4855-99cc-18e80336aa8a)
![image](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/9dec139b-456a-4734-aa2f-78328f35be9e)


## Rede 2

Na segunda rede de Classe B, serão utilizados 10 computadores conectados a um Switch específico. Os endereços IP atribuídos aos computadores serão:

- Intervalo de IPs: 128.1.1.10 a 128.1.1.19

O Gateway para essa rede será:

- IP do Gateway: 128.1.1.1

Essas configurações serão aplicadas aos dispositivos na topologia de rede criada no Packet Tracer.

![rede-um](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/988f4d7f-834a-4b1b-b2c6-d352060a7eff)

## Rede 3

Dentro da segunda rede Classe C, serão empregados 5 computadores, onde 2 deles estarão conectados a um Switch designado, enquanto os 3 restantes serão ligados a um HUB específico. Os endereços IP atribuídos aos computadores serão os seguintes:

- Intervalo de IPs: 192.168.1.10 a 192.168.1.14

O Gateway para essa rede será:
- IP do Gateway: 192.168.1.1

![rede-um-hub](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/b704063b-ce03-483e-97b3-f86eda1bbe03)
![rede-um-switch](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/629a4b63-3855-4e9e-8a6d-1ab9ddcd29e2)