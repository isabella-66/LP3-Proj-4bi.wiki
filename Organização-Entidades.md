## USUÁRIO (Isa)

### Atributos ~
* Id / Id;
* Nome / Name;
* Sobrenome / Lastname;
* Cargo / Occupation;
* Horário de entrada / EntryTime;
* Horário de saída / DepartureTime.


### Páginas ~
**Principal**
* Tabela listando todos os funcionários;
* Botões CRUD.

**Detalhes**
* Dados de um funcionário;
* Botões deletar e atualizar.

***

## FILME (Isa)

### Atributos ~
* Id / Id;
* Título / Title;
* Direção / Director;
* Sinopse / Description;
* Duração;
* Quantidade de ingressos / Ticket;
* Horário da sessão / Session;
* Sala / MovieTheater.


### Páginas ~
**Principal**
* Tabela listando todos os filmes e os dados título, direção, e duração;
* Botões CRUD.

**Detalhes**
* Dados do filme;
* Tabela com listagem de sessões e seus dados (horário, sala e quantidade de ingressos);
* Botões deletar e atualizar filme;
* Botão detalhar sala.

***

## SALAS DE CINEMA (Ana)

### Atributos ~
* Id;
* Número;
* Número de assentos;
* Corredor (localização);


### Páginas ~
**Principal**
* Tabela listando todas as salas de cinema;
* Botões CRUD - deletar, atualizar e visualizar.

**Detalhes**
* Dados da sala de cinema - id, número, número de assentos e corredor.

***

## HORÁRIOS DE LIMPEZA (Ana)

### Atributos ~
* Id;
* Horário de início;
* Horário de término;
* Funcionário;
* Sala;


### Páginas ~
**Principal**
* Tabela listando todas os horários de limpeza;
* Botões CRUD - deletar, atualizar e visualizar.

**Detalhes**
* Dados do horário de limpeza - id, horário de início, horário de término, funcionário e sala.


## LOJA (Gustavo)

### Atributos ~
* Id;
* Name;
* Description;


### Páginas ~
**Principal**
* Tabela listando todos as lojas;
* Botões CRUD.

**Detalhes**
* Dados da loja
* Botões deletar e atualizar
* Dados dos produtos associados
* CRUD dos produtos

***

## PRODUTOS (Gustavo)

### Atributos ~
* Id;
* Name;
* Price;
* Description;
* Quantity;
* StoreId;

### Páginas ~
**Principal**
* Tabela listando todos os produtos;
* Botões de detalhes, atualizar e remover.

**Detalhes**
* Dados do produto;
* Botões deletar e atualizar produto;

***