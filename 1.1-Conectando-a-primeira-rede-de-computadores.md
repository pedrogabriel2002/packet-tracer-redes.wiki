# Conectando a rede de computadores

Nesta seção, abordaremos a interligação de todas as redes de computadores de classes distintas, estabelecendo a comunicação entre elas.

## Switches e HUBs

Na seção anterior, dividimos algumas redes, conectando-as a equipamentos distintos. Agora, para interligar essas redes, faremos a ligação dos switches e hubs específicos para as redes que compartilham a mesma classe de endereçamento IP.

- Rede 1(Classe A)
![image](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/4a59f993-8f20-4cd7-b118-9488a03529c8)


- Rede 3(Classe C)
![image](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/9b09b9da-6b2a-462b-9b6e-a2e19534b066)

## Router

Agora conectar os três switches a um roteador, que desempenhará o papel de gateway para todas as três redes.

![image](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/38c4e7b7-3f66-47cf-94cd-66989af0306a)

## Configurando o Router

Configuraremos cada porta do roteador com os IPs usados como Gateway em cada rede.

- Rede Classe A: 10.0.0.1
![router-a](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/26e3d944-5534-473b-896d-c78753cce7f2)
- Rede Classe A: 128.1.1.1
![router-b](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/c93a0c3d-80b0-434d-bbd8-0f6ef1313d78)
- Rede Classe A: 192.168.1.1
![router-c](https://github.com/pedrogabriel2002/packet-tracer-redes/assets/71792990/60060bfc-82de-400c-8a5a-e383266c3728)

É importante confirmamos a checkbox de Port Status para On para que o Router funcione.

