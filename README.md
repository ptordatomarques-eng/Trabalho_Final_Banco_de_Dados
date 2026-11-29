# Trabalho_Final_Banco_de_Dados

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

O modelo conceitual identificou as seguintes entidades:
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
Estrutura de dados que entrará no Banco de dados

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
