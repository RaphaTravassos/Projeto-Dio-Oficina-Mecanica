-------------------
# Projeto-Dio-Oficina-Mecanica
_______________

#### 🧰 Sistema Oficina Mecânica


![ExplodeExplotionGIF](https://github.com/user-attachments/assets/b91be3f3-b510-4e83-bb55-6a85d7afca8a)
 


# 📖 Descrição do Projeto

Este projeto consiste na modelagem conceitual e lógica de um Sistema de Controle e Gerenciamento de Ordens de Serviço em uma oficina mecânica.
O objetivo é representar, por meio de um diagrama entidade-relacionamento (DER), as principais entidades, relacionamentos e atributos necessários para o funcionamento do sistema.

_____________

## 🎯 Objetivo

O sistema permite que a oficina gerencie:

- Clientes e seus veículos;

- Ordens de serviço com status e valores;

- Equipes de mecânicos responsáveis pelos serviços;

- Peças utilizadas e controle de estoque;

- Pagamentos dos serviços realizados.

### ℹ️ Entidades Principais:

Entidade:	Descrição	Principais Atributos

Cliente:	Pessoa que leva o veículo à oficina.	idCliente, Nome, Endereço, Telefone

Veículo:	Automóvel pertencente ao cliente.	idVeículo, Placa, Modelo, Ano

Ordem de Serviço (OS): Documento que registra os serviços realizados.	idOS, Data de Emissão, Data de Conclusão, Valor, Status

Equipe Mecânica: 	Grupo de mecânicos que executa as ordens de serviço.	idEquipe, Nome, Especialidade

Tabela de Peças:	Peças e valores unitários usados nos reparos.	idTabela, Quantidade, Valor

Estoque de Peças:	Armazena as quantidades disponíveis de cada peça.	idEstoque, Quantidade

Pagamento do Serviço:	Controle do pagamento das ordens.	idPagamento, Status do Pagamento, Valor


#### 🔀 Relacionamentos:

- Um Cliente possui um ou mais Veículos;

- Um Veículo pode gerar várias Ordens de Serviço;

- Cada Ordem de Serviço é atribuída a uma Equipe Mecânica;

- Uma Equipe Mecânica pode trabalhar em várias OS;

- Cada Ordem de Serviço gera um Pagamento; 

- As Peças utilizadas são controladas via Tabela de Peças e Estoque;

- A Equipe Mecânica valida a retirada das peças do Estoque.

#### 🧱 Diagrama:

O diagrama foi desenvolvido no modelo conceitual/lógico (DER), representando todas as entidades e seus relacionamentos, conforme a narrativa do desafio.

<img width="980" height="760" alt="Oficina mecanica Refinado" src="https://github.com/user-attachments/assets/0bf8567c-74db-4d27-afde-584684870f9c" />


________________________

#### 🧑‍💻 Autor:

Desenvolvido por Raphael Travassos

Para o desafio de projeto da DIO.me: Modelagem Conceitual de Banco de Dados — Oficina Mecânica
