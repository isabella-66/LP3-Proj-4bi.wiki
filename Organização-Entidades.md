## USUÁRIO / EMPLOYEE (Isa)

### Atributos ~
* Id / Id int;
* Nome / Name string;
* Sobrenome / Lastname string;
* Data de nascimento / Birth string;
* Cargo / Occupation string;
* Horário de entrada / EntryTime TimeSpan;
* Horário de saída / DepartureTime TimeSpan.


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
* Id;
* Título;
* Direção;
* Sinopse;
* Duração;
* Quantidade de ingressos;
* Horário da sessão;
* Sala.


### Páginas ~
**Principal**
* Tabela listando todos os filmes e os dados título, direção, e duração;
* Botões CRUD.

**Detalhes**
* Dados do filme;
* Tabela com listagem de sessões e seus dados (horário, sala e quantidade de ingressos);
* Botões deletar e atualizar filme;
* Botões CRUD sessão;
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