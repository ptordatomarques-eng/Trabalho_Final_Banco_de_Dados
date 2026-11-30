# Trabalho Final Banco de Dados

# 1. Cenário

# 1.1 Descrição da empresa
A empresa fictícia PetVida Clínica Veterinária é uma clínica especializada no atendimento e tratamento de animais domésticos.
A clínica possui cinco funcionários, sendo três médicos veterinários, uma recepcionista e um auxiliar administrativo. Seu público é composto por donos de cães, gatos e outros animais domésticos que procuram serviços de consultas, vacinação, exames, cirurgias e acompanhamento veterinário.

Atualmente, a clínica realiza seus atendimentos de maneira manual. Os dados dos clientes e dos animais são registrados em fichas de papel, os agendamentos são controlados por uma agenda física e os pagamentos são anotados em planilhas separadas.
Com o crescimento da quantidade de clientes e atendimentos, a administração percebeu a necessidade de informatizar seus processos, centralizando as informações em um único sistema.

# 1.2 Problema ou necessidade que será resolvida pelo sistema
A clínica enfrenta dificuldades para organizar suas atividades devido à falta de um sistema informatizado integrado.
Entre os principais problemas identificados estão:

•	Dificuldade para localizar rapidamente os dados dos clientes e dos animais.
•	Perda de informações sobre consultas, diagnósticos e tratamentos realizados.
•	Conflitos de horários e falhas no agendamento de consultas.
•	Dificuldade para acompanhar os procedimentos realizados em cada atendimento.
•	Falta de controle eficiente dos pagamentos, incluindo valores pendentes e parcelamentos.
•	Dificuldade para consultar o histórico de atendimento dos animais.
Para resolver esses problemas, a PetVida necessita de um Sistema de Gestão de Clínica Veterinária que permita cadastrar clientes, animais e veterinários, registrar consultas, controlar procedimentos e organizar os pagamentos.

O sistema deverá armazenar todas as informações em um banco de dados, permitindo que os funcionários autorizados consultem e atualizem os registros de maneira rápida e segura.

Com a implantação do sistema, espera-se reduzir erros administrativos, melhorar a organização dos atendimentos e proporcionar um serviço mais eficiente aos clientes e seus animais.

# 1.3 Identificação das Entidades, Atributos e Relacionamentos
Com base nas necessidades da clínica, foram identificadas sete entidades principais para o desenvolvimento do banco de dados.
Entidades e atributos
# Entidade
   Cliente	                 
   Telefone                 
   Animal	                  
   Veterinário	             
   Consulta	               
   Procedimento         
   Consulta_Procedimento	    
   Pagamento

  # Atributos
   id_cliente, nome, CPF, e-mail, endereço
   
   id_telefone, id_cliente, numero_telefone
   
   id_animal, nome, raça, sexo, data de nascimento, peso, id_cliente
	  
   id_veterinario, nome, CPF, crmv, especialidade
   
   id_consulta, data, motivo, diagnóstico, observações, id_animal, id_veterinario
	  
   id_procedimento, nome, descrição
   
   id_consulta, id_procedimento, quantidade
   
   id_pagamento, data do pagamento, valor, forma de pagamento,  id_consulta
  
Os identificadores de cada entidade são utilizados como chaves primárias (PK). Os campos que fazem referência a outras entidades são chaves estrangeiras (FK).

# Relacionamentos entre as entidades
Cliente e Animal — 1:N
Um cliente pode possuir um ou vários animais cadastrados na clínica. Cada animal está vinculado a um único cliente responsável.

Animal e Consulta — 1:N
Um animal pode realizar várias consultas ao longo do tempo. Cada consulta é registrada para um único animal.

Veterinário e Consulta — 1:N
Um veterinário pode realizar diversas consultas. Cada consulta é atribuída a um único veterinário responsável pelo atendimento.

Consulta e Procedimento — N:N
Uma consulta pode incluir vários procedimentos, como vacinação, exames e cirurgias. Um procedimento também pode ser realizado em diversas consultas. Esse relacionamento é representado pela entidade associativa Consulta_Procedimento.

Consulta e Pagamento — 1:N
Uma consulta pode possuir um ou vários pagamentos, permitindo o controle de parcelamentos. Cada pagamento está vinculado a uma única consulta.

Cliente e telefone - 1:N
Um cliente pode possuir um ou vários telefones cadastrados na clínica. Cada telefone está vinculado a um único cliente.

# 1.4 Resultado esperado
Com a implementação do Sistema de Gestão de Clínica Veterinária, a PetVida pretende informatizar seus processos administrativos e operacionais, facilitando o acesso às informações dos clientes e animais, o controle dos agendamentos, o registro dos atendimentos e o acompanhamento financeiro.

O banco de dados deverá garantir que as informações estejam organizadas, relacionadas e disponíveis para consulta, contribuindo para a melhoria da qualidade dos serviços prestados pela clínica.

# 2. Modelagem Conceitual

Foram identificadas as seguintes entidades na modelagem conceitual:
<img width="1917" height="911" alt="DER" src="https://github.com/user-attachments/assets/72c9d571-e8db-42da-92f4-33c999d85ab9" />
As entidades que foram colocadas no modelo conceitual foi:

Cliente - Animal - Consulta - Procedimento - Pagamento - Veterinário

# 3. Modelagem Lógica

A conversão do modelo conceitual para o modelo lógico ficou assim:
<img width="1432" height="915" alt="MER" src="https://github.com/user-attachments/assets/f6f1975c-0ad7-4b5e-bf01-7a0ee6042223" />

# 4. Modelagem Física
O Banco de dados físico ficou assim
<img width="1136" height="752" alt="Captura de tela 2026-11-29 192636" src="https://github.com/user-attachments/assets/05a2a45b-ad7c-41b8-b639-7a5dae0cb8fb" />

# 4.1 Criação das Tabelas

# Animal
<img width="1836" height="842" alt="Criação da tabela (animal)" src="https://github.com/user-attachments/assets/0d519515-9e19-421f-8168-951642a30075" />

CREATE TABLE animal (

  id_animal INT PRIMARY KEY,
  
  nome VARCHAR(30) NOT NULL,
  
  raca VARCHAR(25) NOT NULL,
  
  sexo VARCHAR(15) NOT NULL,
  
  data_nascimento DATE NOT NULL,
  
  peso DECIMAL(10,2) NOT NULL,
  
  id_cliente INT NOT NULL REFERENCES cliente(id_cliente)
  
  );
  
# Cliente
<img width="1841" height="492" alt="Captura de tela 2026-11-29 203245" src="https://github.com/user-attachments/assets/943504d2-3763-42ac-8602-02d53acc0ff9" />

CREATE TABLE cliente (

  id_cliente INT PRIMARY KEY,
  
  nome VARCHAR(70) NOT NULL,
  
  cpf VARCHAR(11) NOT NULL,
  
  email VARCHAR(70) NOT NULL UNIQUE,
  
  endereco VARCHAR(50) NOT NULL
  
  );
# Consulta
<img width="1832" height="831" alt="Criação da tabela (consulta)" src="https://github.com/user-attachments/assets/f03e79ee-20b4-4e8e-846e-cb21fde24c54" />

CREATE TABLE consulta (

  id_consulta INT PRIMARY KEY,

  data DATE NOT NULL,

  motivo VARCHAR(40) NOT NULL,

  diagnostico VARCHAR(50) NOT NULL,

  observacoes VARCHAR(100) NOT NULL,

  id_animal INT NOT NULL REFERENCES animal(id_animal),

  id_veterinario INT NOT NULL REFERENCES veterinario(id_veterinario)

  );

# Consulta_procedimento
<img width="1840" height="841" alt="Criação da tabela (consulta_procedimento)" src="https://github.com/user-attachments/assets/23210d3d-54ad-4bab-a616-51cda65aae2b" />

CREATE TABLE consulta_procedimento (

  id_procedimento INT NOT NULL REFERENCES procedimento(id_procedimento),

  id_consulta INT NOT NULL REFERENCES consulta(id_consulta),

  quantidade INT NOT NULL
  
  );

# Pagamento
<img width="1840" height="482" alt="Captura de tela 2026-11-29 194444" src="https://github.com/user-attachments/assets/efd648e1-9e6f-4edf-8da7-764625c1121d" />

CREATE TABLE pagamento (

  id_pagamento INT PRIMARY KEY,

  data_pagamento DATE NOT NULL,

  valor DECIMAL(10,2) NOT NULL,

  forma_pagamento VARCHAR(35) NOT NULL,

  id_consulta INT NOT NULL REFERENCES consulta(id_consulta)

);

# Procedimento
<img width="1843" height="842" alt="Criação da tabela (procedimento)" src="https://github.com/user-attachments/assets/b34cb9a9-81b5-4b11-a409-7135cbdebed4" />

CREATE TABLE procedimento (

  id_procedimento INT PRIMARY KEY,

  nome VARCHAR(80) NOT NULL,

  descricao VARCHAR(250) NOT NULL

  );

# Telefone
<img width="1833" height="835" alt="Criação da tabela (telefone)" src="https://github.com/user-attachments/assets/2976ec60-3c32-4a03-b384-ba96cb1bff61" />

CREATE TABLE telefone (

  id_telefone INT PRIMARY KEY,

  id_cliente INT NOT NULL REFERENCES cliente(id_cliente),

  numero_telefone VARCHAR(15) NOT NULL

);

# Veterinario
<img width="1847" height="842" alt="Criação da tabela (veterinario)" src="https://github.com/user-attachments/assets/41c57d58-3a72-44b2-8248-abcbee00a471" />

CREATE TABLE veterinario (

  id_veterinario INT PRIMARY KEY,

  nome VARCHAR(70) NOT NULL,

  cpf VARCHAR(11) NOT NULL,

  especialidade VARCHAR(50) NOT NULL,

  crmv VARCHAR(20) NOT NULL UNIQUE

);
# 5. Dados
Foram ao todo 4000 dados registrados em um total de 8 tabelas, sendo eles:

• Animal: 500 registros

• Cliente: 500 registros

• Consulta: 500 registros

• Consulta_pagamento: 500 registros

• Pagamento: 500 registros

• Procedimento: 500 registros

• Telefone: 500 registros

• Veterinário: 500 registros

# 5.1 Criação dos Dados
Estrutura de dados que será armazenada no Banco de Dados

# Tabela - Animal
https://github.com/user-attachments/assets/dec3bc1a-2264-428b-a792-066b3c5688f6

# Tabela - Cliente
https://github.com/user-attachments/assets/5e0df9d8-a6eb-4081-b96f-68f5373a41d5

# Tabela - Consulta
https://github.com/user-attachments/assets/c9ebf3a6-3794-4d0a-a05e-003a9bae6d23

# Tabela - Consulta_procedimento
https://github.com/user-attachments/assets/b134f11a-129f-4b9d-b1c1-7fa6b97bbe6b

# Tabela - Pagamento
https://github.com/user-attachments/assets/bb9498ff-8706-4bbe-9130-ba2040e7e480

# Tabela - Procedimento
https://github.com/user-attachments/assets/fcbf264a-c4b7-4c8d-a55a-5a047f65d562

# Tabela - Telefone
https://github.com/user-attachments/assets/e98797d7-487b-4dad-9524-0b162b15ee78

# Tabela -Veterinário
https://github.com/user-attachments/assets/098482e4-0226-44e9-a954-8c7458a57afc

# 5.2 Dados nas Tabelas
No final do processo de criação de dados, assim ficou os dados nas suas respectivas tabelas:

# Tabela - Animal
<img width="1832" height="837" alt="Dados da tabela (animal)" src="https://github.com/user-attachments/assets/b681d02f-286d-46ce-8a05-70e894bbc8d2" />

# Tabela - Cliente 
<img width="1832" height="841" alt="Dados da tabela (cliente)" src="https://github.com/user-attachments/assets/0b403bb7-7879-4328-b580-a286185bb66b" />

# Tabela - Consulta
<img width="1831" height="840" alt="Dados da tabela (consulta)" src="https://github.com/user-attachments/assets/134db6c0-c755-4348-9231-cd772ac11873" />

# Tabela - Consulta_procedimento
<img width="1832" height="840" alt="Dados da tabela (consulta_procedimento)" src="https://github.com/user-attachments/assets/eb948ce9-97b5-4f70-a4a5-0360980066f8" />

# Tabela - Pagamento
<img width="1833" height="847" alt="Dados da tabela (pagamento)" src="https://github.com/user-attachments/assets/57fcfa06-dbbd-477f-b841-2b54c6427e37" />

# Tabela - Procedimento
<img width="1833" height="842" alt="Dados da tabela (procedimento)" src="https://github.com/user-attachments/assets/081f3369-32e4-4dca-b382-bc8d88a0b8cb" />

# Tabela - Telefone
<img width="1833" height="837" alt="Dados da tabela (telefone)" src="https://github.com/user-attachments/assets/8678b179-395a-4156-a1f0-708cf1c6f02c" />

# Tabela - Veterinário
<img width="1836" height="842" alt="Dados da tabela (veterinario)" src="https://github.com/user-attachments/assets/53d8106e-733f-4894-8b4e-d1a64dcf10ad" />

# 6. CRUD
Para exibir funcionamento do CRUD, simulou-se um atendimento veterinário com a utilização das oito tabelas estruturadas no banco de dados PetVida.

De começo, foram inseridos os registros referentes ao animal, cliente, consulta, pagamento, procedimento, telefone e veterinário, incluindo a associação entre consulta e procedimento.

# CRUD da tabela - Animal
<img width="1843" height="837" alt="Tabela animal(create)" src="https://github.com/user-attachments/assets/36c0eb6d-9fa5-41ee-8339-3bd51068dd5b" />
<img width="1842" height="843" alt="Tabela animal (read)" src="https://github.com/user-attachments/assets/362409d8-0307-41ae-a39b-41579231f1f4" />
<img width="1845" height="845" alt="Tabela animal (update)" src="https://github.com/user-attachments/assets/88d254db-0d67-4d7e-8447-4f6841ab03a1" />
<img width="1843" height="838" alt="Tabela animal (delete)" src="https://github.com/user-attachments/assets/9a70d832-f6e8-49c2-b7f1-cf2892a40e48" />

INSERT INTO animal (id_animal, nome, raca, sexo, data_nascimento, peso, id_cliente)

VALUES (501,'Juca','Pug','M','2022-02-02',9.7,36)

RETURNING *;

SELECT * FROM animal WHERE id_animal = 501;

UPDATE animal set nome = 'Marrom' WHERE id_animal = 501

RETURNING *;

DELETE FROM animal WHERE id_animal = 501

RETURNING *;

# CRUD da tabela - Cliente
<img width="1841" height="840" alt="tabela Cliente (create) (1)" src="https://github.com/user-attachments/assets/eb8f2814-2e8c-4398-a124-d2460f53b85c" />
<img width="1843" height="843" alt="tabela Cliente (read) (2)" src="https://github.com/user-attachments/assets/72951839-e39e-4c18-a7d9-732dd36514f7" />
<img width="1841" height="842" alt="tabela Cliente (update) (3)" src="https://github.com/user-attachments/assets/21a02ffb-f75b-40e4-852b-7f1db9c82da1" />
<img width="1842" height="845" alt="tabela Cliente (delete) (4)" src="https://github.com/user-attachments/assets/c193ee44-963e-408f-8f2c-deec498f550e" />

INSERT INTO cliente (id_cliente, nome, cpf, email, endereço)

VALUES (501,'Yasmin','24278680198','yasmin501@example.com','Avenida Brasil, 2831')

RETURNING *;

SELECT * FROM cliente WHERE id_cliente = 501;

UPDATE cliente set cpf = 44685816890 WHERE id_cliente = 501

RETURNING *;

DELETE FROM cliente WHERE id_cliente = 501

RETURNING *;

# CRUD da tabela - Consulta
<img width="1845" height="840" alt="Tabela consulta (create)" src="https://github.com/user-attachments/assets/4420ff9d-bcac-44db-81c3-159eb2552688" />
<img width="1845" height="841" alt="Tabela consulta (read)" src="https://github.com/user-attachments/assets/dfec1837-25f0-496e-9e26-37713038212f" />
<img width="1842" height="842" alt="Tabela consulta (update)" src="https://github.com/user-attachments/assets/080d189d-bcf3-450b-a52f-bc30ced05294" />
<img width="1842" height="842" alt="Tabela consulta (delete)" src="https://github.com/user-attachments/assets/e46d9044-22bf-40b5-aa10-6b6d59ed6d07" />

INSERT INTO consulta (id_consulta, data, motivo, diagnostico, observações, id_animal, id_veterinario)

VALUES (501,'2024-12-12','Tosse persistente','Traqueobronquite','Prescrito antibiótico e expectorante; evitar contato com outros animais',491,319)

RETURNING *;

SELECT * FROM consulta WHERE id_consulta = 100;

UPDATE consulta set motivo = 'Perda de pelos' WHERE id_consulta = 501

RETURNING *;

DELETE FROM consulta WHERE id_consulta = 501

RETURNING *;

# CRUD da tabela - Consulta_procedimento
<img width="1845" height="843" alt="Tabela consulta_procedimento (create)" src="https://github.com/user-attachments/assets/f928cea0-4be8-4f21-a914-ce83576500e6" />
<img width="1842" height="842" alt="Tabela consulta_procedimento (read)" src="https://github.com/user-attachments/assets/aac9db1e-3aa2-43ae-aa93-41e1d78c990c" />
<img width="1837" height="840" alt="Tabela consulta_procedimento (update)" src="https://github.com/user-attachments/assets/6191e693-b833-42b5-918e-8e2a725f7a2c" />
<img width="1843" height="842" alt="Tabela consulta_procedimento (delete)" src="https://github.com/user-attachments/assets/65ca442e-45f8-4db6-ac77-872b86589a7d" />

INSERT INTO consulta_procedimento (id_procedimento, id_consulta, quantidade)

VALUES (67,192,1)

RETURNING *;

SELECT * FROM consulta_procedimento WHERE id_procedimento = 67;

UPDATE consulta_procedimento set quantidade = '3' WHERE id_procedimento = 67

RETURNING *;

DELETE FROM consulta_procedimento WHERE id_procedimento = 67

RETURNING *;

# CRUD da tabela - Pagamento
<img width="1841" height="843" alt="Tabela pagamento (create)" src="https://github.com/user-attachments/assets/08213397-7390-4290-9e2e-9cf9cabdc27f" />
<img width="1843" height="843" alt="Tabela pagamento (read)" src="https://github.com/user-attachments/assets/4be5ca51-2296-45ec-8b45-4076b2cfce8f" />
<img width="1842" height="845" alt="Tabela pagamento (update)" src="https://github.com/user-attachments/assets/78323df4-cfdb-4b40-98df-fc9c9264f3a4" />
<img width="1845" height="837" alt="Tabela pagamento (delete)" src="https://github.com/user-attachments/assets/95a1ace5-37ae-4cd4-a155-ab04287eab1c" />

INSERT INTO pagamento (id_pagamento, data_pagamento, valor, forma pagamento, id_consulta)

VALUES (501,'2024-05-29', 145.00, 'Cartão de Débito',47)

RETURNING *;

SELECT * FROM pagamento WHERE id_pagamento = 489;

UPDATE pagamento set data_pagamento = '2025-06-04' WHERE id_pagamento = 501

RETURNING *;

DELETE FROM pagamento WHERE id_pagamento = 501

RETURNING *;

# CRUD da tabela - Procedimento
<img width="1842" height="842" alt="Tabela procedimento (create)" src="https://github.com/user-attachments/assets/014225f1-e191-46c9-b48c-c8118b11e943" />
<img width="1845" height="846" alt="Tabela procedimento (read)" src="https://github.com/user-attachments/assets/2682447e-da27-47fb-9aa5-ac2b54ef0d0b" />
<img width="1846" height="845" alt="Tabela procedimento (update)" src="https://github.com/user-attachments/assets/4824faca-1cc8-4bc6-b31c-d26d1691b2c8" />
<img width="1845" height="841" alt="Tabela procedimento (delete" src="https://github.com/user-attachments/assets/debb0a2e-f033-4ab4-9e01-8e9ea6e856a0" />

INSERT INTO procedimento (id_procedimento, nome, descricao)

VALUES (501,'Radiografia de joelho em gatos','Radiografia de joelho em gatos, para avaliação de estruturas e auxílio ao diagnóstico por imagem')

RETURNING *;

SELECT * FROM procedimento WHERE id_procedimento = 250;

UPDATE procedimento set nome = 'Radiografia de articulação coxofemoral em cães' WHERE id_procedimento = 501

RETURNING *;

DELETE FROM procedimento WHERE id_procedimento = 501

RETURNING *;

# CRUD da tabela - Telefone
<img width="1847" height="840" alt="Tabela telefone (create)" src="https://github.com/user-attachments/assets/e46b4326-f30b-44c5-a75d-fb4b0becc0c2" />
<img width="1841" height="836" alt="Tabela telefone (read)" src="https://github.com/user-attachments/assets/a5986566-0ebc-47a8-bfd2-ddb0e4c2c0ab" />
<img width="1842" height="842" alt="Tabela telefone (update)" src="https://github.com/user-attachments/assets/ca5d14d6-d89a-4801-bbfe-2105eeb351df" />
<img width="1843" height="837" alt="Tabela telefone (delete)" src="https://github.com/user-attachments/assets/83818eca-4814-4eac-99bb-d4ff41bce7e6" />

INSERT INTO telefone (id_telefone, id_cliente, numero_telefone)

VALUES (501,49,'31919054489')

RETURNING *;

SELECT * FROM telefone WHERE id_telefone = 99;

UPDATE telefone set numero_telefone = '16996211981' WHERE id_telefone = 501

RETURNING *;

DELETE FROM telefone WHERE id_telefone = 501

RETURNING *;

# CRUD da tabela - Veterinário
<img width="1842" height="847" alt="Tabela veterinario (create)" src="https://github.com/user-attachments/assets/c6f530b0-8be0-4b92-9c09-69efc3723e57" />
<img width="1842" height="842" alt="Tabela veterinario (read)" src="https://github.com/user-attachments/assets/211fd390-55ae-404e-808a-f5fd4c6400be" />
<img width="1842" height="842" alt="Tabela veterinario (update)" src="https://github.com/user-attachments/assets/49bc7494-b942-4fc7-8d17-ba50ea67fcba" />
<img width="1842" height="842" alt="Tabela veterinario (delete)" src="https://github.com/user-attachments/assets/a94ba3d7-6332-430c-a244-5abd0a1dcbf9" />

INSERT INTO veterinario (id_veterinario, nome, cpf, especialidade, crmv)

VALUES (501,'Eduardo','36134125270','Cardiologia Veterinária','CRMV-PR 29929')

RETURNING *;

SELECT * FROM veterinario WHERE id_veterinario = 22;

UPDATE veterinario set especialidade = 'Odontologia Veterinária' WHERE id_veterinario = 501

RETURNING *;

DELETE FROM veterinario WHERE id_veterinario = 501

RETURNING *;
