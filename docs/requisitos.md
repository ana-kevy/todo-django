Documento de Requisitos

1 Introdução
1.1 Propósito do documento
Este documento propõe a especificação dos requisitos do sistema Conexão Jovem, uma plataforma de empregabilidade voltada a jovens em busca do primeiro emprego, estágio ou bolsa de pesquisa.
1.2 Escopo do produto
O sistema tem como objetivo auxiliar a inserção de jovens no mercado de trabalho, facilitando o processo de busca de vagas, capacitação, criação de currículos, simulação de entrevistas e conexão com empresas e projetos de pesquisa.
1.3 Visão geral do documento
Este documento apresenta uma visão geral do sistema, descrevendo suas funcionalidades e delimitações de requisitos, seja pelo contexto no qual será aplicado ou por questões de segurança e usabilidade.
2 Descrição Geral
O sistema Conexão Jovem auxiliará no gerenciamento de vagas, perfis e processos de seleção, no qual jovens poderão se cadastrar, buscar vagas e capacitações, enquanto empresas poderão publicar vagas e visualizar candidatos. Também contará com perfis de administradores e mentores para suporte e orientação.
2.1 Perspectiva de Produto
O sistema opera com uma máquina-servidor que gerencia o banco de dados e controla o acesso às informações, as quais podem ser consultadas, modificadas ou excluídas, de acordo com o grau de permissão do usuário logado (candidato, empresa, mentor, administrador).
2.2 Restrições Gerais
Para acessar o sistema, cada jovem, empresa ou mentor deverá realizar cadastro prévio, um sistema de cadastro e login. O administrador terá acesso ao gerenciamento geral dos cadastros e conteúdos. As empresas poderão acessar informações de candidatos apenas para processos seletivos.


3 Requisitos
3.1 Requisitos Funcionais

RF001
Administrador deve poder realizar o cadastro e manutenção de dados de empresas e mentores
Detalhes
Dados de empresas: razão social, CNPJ, endereço, área de atuação. Dados de mentores: nome, CPF, formação, áreas de orientação.
Restrições
-
Responsável
Administrador
Importância
[ X ] Obrigatório [  ] Importante  [  ] Desejável


RF002
Empresas devem poder cadastrar vagas de primeiro emprego, estágio ou pesquisa
Detalhes
Dados da vaga: cargo, requisitos, local, tipo (emprego, estágio, bolsa), remuneração, carga horária.
Importância
[  ] Obrigatório [ X ] Importante  [  ] Desejável


RF003
Jovem deve poder cadastrar e editar seu currículo online
Detalhes
Dados: nome, cpf, endereço, formação, experiências, cursos, habilidades, link de portfólio 
Importância
[  ] Obrigatório [ X ] Importante  [  ] Desejável


RF004
Chat funcional
Detalhes
A empresa poderá se comunicar com o candidato para comunicação
Importância
[  ] Obrigatório [ X ] Importante  [  ] Desejável


RF005
As empresas podem procurar candidatos por filtros
Detalhes
Com determinados tipos de características as empresas poderão procurar jovens
Importância
[   ] Obrigatório [ X ] Importante  [   ] Desejável

	
RF006
O perfil do candidato disponibilizará o que ele procura e o que está apto para o momento
Detalhes
Se o jovem estiver procurando por pesquisa, somente, seu perfil indicará, assim como demais opções a partir do interesse do usuário
Importância
[  ] Obrigatório [ X ] Importante  [  ] Desejável

		
RF007
Identificação de acesso deve ser feito via login
Detalhes
Os tipos de identificações são referentes a administradores, candidatos e empresas.
Importância
[ X ] Obrigatório [  ] Importante  [  ] Desejável

	
RF008
O perfil dos usuários (seja candidato ou empresa) deve mostrar as áreas de interesse
Detalhes
Com essa visualização de ramo, tanto usuários e as empresas poderão otimizar tempo 
Importância
[ X ] Obrigatório [   ] Importante  [  ] Desejável






RNF003
Deve ser feito o backup do banco de dados a cada 7 dias
Detalhes
Os backup serão feitos de forma automática em um dia específico

3.2 Requisitos não Funcionais
