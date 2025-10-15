#  Modelo Conceitual – Oficina Mecânica

Este projeto apresenta um modelo conceitual de banco de dados para um sistema de controle e gerenciamento de ordens de serviço em uma oficina mecânica.

##  Objetivo

Criar um esquema conceitual com base na narrativa fornecida, representando as entidades, atributos e relacionamentos necessários para o funcionamento do sistema da oficina.

##  Contexto

Clientes levam seus veículos à oficina para consertos ou revisões periódicas. Cada veículo é atribuído a uma equipe de mecânicos, que identifica os serviços necessários e preenche uma Ordem de Serviço (OS) com data de entrega. O valor da OS é calculado com base em uma tabela de referência de mão de obra e nas peças utilizadas. A execução dos serviços é autorizada pelo cliente e realizada pela mesma equipe.

##  Entidades

- **Cliente**: id_cliente (PK), nome, telefone, endereço
- **Veículo**: placa (PK), modelo, marca, ano, id_cliente (FK)
- **Equipe**: id_equipe (PK), nome
- **Mecânico**: id_mecanico (PK), nome, endereço, especialidade, id_equipe (FK)
- **Ordem_Serviço**: numero_os (PK), data_emissao, data_conclusao, status, valor_total, id_veiculo (FK), id_equipe (FK)
- **Serviço**: id_servico (PK), descricao, valor_mao_obra
- **Peça**: id_peca (PK), nome, valor_unitario
- **Item_Serviço**: id_item_servico (PK), id_os (FK), id_servico (FK), quantidade
- **Item_Peça**: id_item_peca (PK), id_os (FK), id_peca (FK), quantidade

##  Relacionamentos

- Um cliente pode ter vários veículos
- Um veículo pode gerar várias ordens de serviço
- Cada ordem de serviço é atribuída a uma equipe
- Uma equipe possui vários mecânicos
- Uma ordem de serviço pode conter vários serviços e várias peças
- Cada serviço e peça pode aparecer em várias ordens de serviço

##  Observações

- Os dados do cliente foram assumidos como nome, telefone e endereço, pois não estavam especificados na narrativa.
- A tabela de referência de mão de obra foi representada pela entidade **Serviço**.
- As peças foram modeladas separadamente para permitir múltiplas por OS.
- As entidades associativas **Item_Serviço** e **Item_Peça** permitem detalhar os itens usados em cada OS.

##  Diagrama

O diagrama foi criado com a ferramenta [diagrams.net]
