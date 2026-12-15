# Cisco Packet Tracer Labs

Laboratorios praticos feitos no Cisco Packet Tracer sobre redes locais, enderecamento IPv4, switch e resolucao de problemas.

## Projetos

### 01 - Basic LAN Implementation and Troubleshooting
Pasta: [Projeto_1](./Projeto_1/)

![Topology](./Projeto_1/Topology.png)

O que foi feito:
- Montagem de uma rede LAN com quatro computadores (PC0, PC1, PC2 e PC3) e um switch Cisco 2960 (Switch0).
- Configuracao de enderecos IPv4 e mascaras de sub-rede.
- Testes de conexao com o comando ping.
- Consulta da tabela MAC do switch com show mac address-table.

Arquivos do projeto:
- Arquivo .pkt em Projeto_1/project_pkt/
- Prints dos testes em Projeto_1/Evidence/

---

### 02 - Inter-Network Routing
Pasta: [Projeto_2](./Projeto_2/)

![Topology](./Projeto_2/Evidence/Topology.png)

O que foi feito:
- Conexao de duas redes locais (`192.168.1.0/24` e `192.168.2.0/24`) usando um roteador Cisco 1941 (`Router0`) e dois switches (`Switch0` e `Switch1`).
- Configuracao de enderecos IPv4, mascaras e Default Gateway nos computadores (`PC0` a `PC3`) e nas interfaces do roteador.
- Testes de comunicacao local e remota com `ping` e verificacao do salto pelo gateway com `tracert`.
- Consulta das interfaces e rotas do roteador com `show ip interface brief` e `show ip route`.

Arquivos do projeto:
- Arquivo .pkt em Projeto_2/project_pkt/
- Prints dos testes em Projeto_2/Evidence/

---

### 03 - VLSM IPv4 Subnet Design and Routing
Pasta: [Projeto_3](./Projeto_3/)

![Topology](/Projeto_3/Evidence/topology.png)

O que foi feito:
- Dividi 3 sub-redes distintas (/26, /27 e /28) e fiz a conexao entre as 3 sub-redes.
- Configuracao de enderecos ipv4 com mascaras de sub-rede diferentes.
- Consulta das interfaces e rotas do roteador com `show ip interface brief`.

Arquivos do projeto:
- Arquivo `.pkt` em Projeto_3/
- Prints dos testes em Projeto_3/Evidence/
