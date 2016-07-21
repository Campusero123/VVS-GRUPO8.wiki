###### Versão 1.0 

- 1. Introdução 
   - 1.1 Proposta do Documento de Plano de Teste
- 2. Testes Funcionais
   - 2.1 Questões de Teste de Risco
   - 2.2 Itens que serão testados e não testados
   - 2.3 Abordagem dos testes
   - 2.4 Reguladora de Testes
   - 2.5 Teste com sucesso, critério de falha
   - 2.6 Entradas do teste, critério de saída
   - 2.7 Entregáveis dos testes 
   - 2.8 Suspensão dos testes, critérios de recomeço 
   - 2.9 Ambiente de Testes, recursos humanos, treinamentos necessários
- 3. Testes Unitários 
   - 3.1 Questões de Teste de Risco
   - 3.2 Itens que serão testados e não testados
   - 3.3 Abordagem dos testes
   - 3.4 Reguladora de Testes
   - 3.5 Teste com sucesso, critério de falha
   - 3.6 Entradas do teste, critério de saída
   - 3.7 Entregáveis dos testes 
   - 3.8 Suspensão dos testes, critérios de recomeço 
   - 3.9 Ambiente de Testes, recursos humanos, treinamentos necessários
- 4. Teste de Integração 
   - 4.1 Questões de Teste de Risco
   - 4.2 Itens que serão testados e não testados
   - 4.3 Abordagem dos testes
   - 4.4 Reguladora de Testes
   - 4.5 Teste com sucesso, critério de falha
   - 4.6 Entradas do teste, critério de saída
   - 4.7 Entregáveis dos testes 
   - 4.8 Suspensão dos testes, critérios de recomeço 
   - 4.9 Ambiente de Testes, recursos humanos, treinamentos necessários
- 5. Testes de Aceitação do Usuário
   - 5.1 Questões de Teste de Risco
   - 5.2 Itens que serão testados e não testados
   - 5.3 Abordagem dos testes
   - 5.4 Reguladora de Testes
   - 5.5 Teste com sucesso, critério de falha
   - 5.6 Entradas do teste, critério de saída
   - 5.7 Entregáveis dos testes 
   - 5.8 Suspensão dos testes, critérios de recomeço 
   - 5.9 Ambiente de Testes, recursos humanos, treinamentos necessários
- 6 Aprovação do Plano de Teste
- 7 Referências
--- 


### 1. Introdução 
#### 1.1 Proposta do Documento de Plano de Teste

O Documento de Plano de Teste tem a finalidade de expor o planejamento para a execução dos testes que serão realizados no sistema da AdmiteRH. 
Neste documento estará presente informações sobre o custo para a realização dos testes, os objetivos, as estratégias que serão utilizadas nos testes, assim como o ambiente de testes e os recursos humanos que serão utilizados. 

### 2. Testes Funcionais 
#### 2.1 Questões de Teste de Risco
Os riscos durante a execução dos testes podem ser consultados [clicando neste link]().
#### 2.2 Itens que serão testados e não testados

|ID. Teste |Item para teste | Descrição do Teste | Data do Teste | Responsabilidade| 
|----------|---------------|---------------------|-------------|--------------------|
|TF01 | CSU01-publicar-vagas | Validação da funcionalidade de publicação de vagas por parte de um empresa e a consulta de vagas por parte de um usuário| A Definir. | Equipe de Teste |
|TF02 | CSU02-realizar-inscricao | Validação da funcionalidade de declaração de interesse em um processo seletivo oferecido no sistema. | A definir | Equipe de Teste | 
|TF03 | CSU03-agendar-entrevista | Validar a funcionalidade de agendamento e a atualização do status da inscrição do candidato em um processo seletivo | A definir | Equipe de Teste |
|TF04 | CSU04-entrevistar-candidato | Validação da funcionalidade para marcar a entrevista entre o Analista do RH e o candidato a ser entrevistado | A definir | Equipe de Teste |
|TF05 | CSU05-avaliar-candidatos | Validar a funcionalidade de avaliação dos critérios de seleção de uma vaga de um processo | A definir | Equipe de Teste|
|TF06 | CSU06-reportar-resultado | Validação da funcionalidade reportar os resultados da entrevista para os interessados| A definir | Equipe de Teste|
|TF07 | CSU07-logar-no-sistema | Validação da funcionalidade de autenticação (Logon) no sistema | A definir | Equipe de Teste|
|TF08| CSU08-manter-usuarios | Validação da funcionalidade de persistência dos dados de um usuário do sistema| A definir | Equipe de Teste |
TF09 | CSU09-enviar-email | Validação da funcionalidade de envio de e-mail para os interessados no resultado de um processo seletivo | A definir | Equipe de Teste| 

#### 2.3 Abordagem dos testes

Os testes deverão ser executados utilizando ferramentas para automatização dos testes. Os casos de teste deverão ser escritos previamente para que a execução dos testes se torne mais rápida e eficiente. 

#### 2.4 Reguladora de Testes

Os testes funcionais do sistema devem ser executados de modo automatizado sempre que ocorrer novas modificações no software. 

#### 2.5 Teste com sucesso, critério de falha

Os critérios de falha ou sucesso devem ser definidos na descrição dos testes e devem estar de acordo com o documento de requisitos. 
Para as funcionalidades testadas deverá ser elaborado o relatório de resultados dos testes, com os indicativos da execução como testes com sucesso, com falhas, cobertura de código e a documentação do código. O relatório deve estar de acordo com a especificação do item 2.7 deste documento.

| ID. Teste | Sucesso | Falha |
|---| ----------|------|
|TF01 | Publicação da vaga efetuada, finalização do fluxo principal | Qualquer desvio para os fluxos alternativos ou de exceção | 
|TF02 | Inscrição realizada no processo, finalização do fluxo principal | Desvio para os fluxos 8 ou 9 |
|TF03 | Agendamento realizado e e-mail enviado, finalização do fluxo principal | Não estar logado no sistema; Não possuir processos seletivos em andamento; Não existir vagas para inscrição|
|TF04 | Atualização da situação da entrevista atualizada para "EFETUADA", finalização do fluxo principal | Não existirem entrevistas para realizar; Falta de dados para atualização da situação | 
|TF05 | Atualização da situação para "APROVADA_CONVOCADA" ou "APROVADA" | Não atualização da situação por não atender a RN08 |
|TF06 | Emissão da lista de aprovados, finalização do fluxo principal | Não geração do documento (PDF); Erro ao enviar e-mail de sobre o resultado; Sem candidatos com a situação "APROVADA_CONVOCADA"|
| TF07 | Autenticação realizada, finalização do fluxo principal | Não possuir cadastro no sistema; Erro nos dados informados |
| TF08 | Mensagem de Dados salvos com sucesso, finalização do fluxo principal| Quantidade de dados incorretos; informações incorretas; falha na persistência | 
|TF09| E-mail enviado com sucesso, finalização do fluxo principal | Erro ao enviar e-mail; endereço de e-mail inválido | 

#### 2.6 Entradas do teste, critério de saída

| ID. Teste | Entrada | Saída|
|-----------|-----------|------|
|TF01 | CNPJ Inválido | Desvio para fluxo de exceção 9.1 |
|TF01 | Nome da Empresa Inválido | Desvio para fluxo de exceção 9.1|
|TF01 | CNPJ válido  | Exibição da lista de processos seletivos |
|TF01 | Nome da Empresa válido | Exibição da lista de processos seletivos |
|TF02 | Nome da Empresa inválido | Exibição da Mensagem 020 | 
|TF02 | Nome da Empresa válido e vagas disponíveis | Lista de processos |
|TF02 | Inscrição no processo e não logado | Redirecionamento para página de logon |
|TF02 | Inscrição no processo e logado | Atualização da situação para "ATIVA" |
|TF02 | Consulta Inscrição inválida | Desvio para o fluxo alternativo 9.1 |
|TF02 | Consulta Inscrição válida | Exibição dos dados da inscrição |
|TF03 | Nome da empresa inválido | Exibição de mensagem de erro |
|TF03 | Confirmação de agendamento | Atualização da situação para "ATIVA"|
|TF04 | CPF Inválido | Exibição da mensagem 025|
|TF04 | CPF Válido | Exibição dos dados do candidato (Nome, horário da entrevista) |
|TF04 | Atribuição de notas da entrevista | Atualização da situação para "EFETUADA" e exibição da mensagem 013|
|TF04 | Não Atribuição de notas da entrevista | Exibição de mensagem sobre falta de dados | 
|TF05 | Candidato aprovado e quantidade de aprovados menor que quantidade de vagas | Atualização da situação para "APROVADA_CONVOCADA" |
|TF05 | Candidato aprovado e quantidade de aprovados maior que a quantidade de vagas | Atualização da situação para "APROVADA" |
|TF05 | Candidato não aprovado | Exibição de mensagem de não aprovação do candidato|

#### 2.7 Entregáveis dos testes 

Após a realização dos testes deverá ser elaborado um relatório através de uma ferramenta para controle e gerencia da execução de testes. O relatório deve conter os resultados sobre os testes com falhas, testes com sucesso, cobertura do código e a porcentagem de documentação do código testado. 

#### 2.8 Suspensão dos testes, critérios de recomeço 

Pode haver a suspensão na execução dos testes quando:
- Casos de testes não realizam a cobertura prevista no planejamento.
- Requisitos de sucesso dos testes foram modificados.

Os critérios para o recomeço da execução dos testes são: 

- Melhorar os casos de teste para cobrir mais linhas de código 
- Adequar os casos de teste para atender as modificações nos requisitos

#### 2.9 Ambiente de Testes, recursos humanos, treinamentos necessários

Para a execução dos teste é necessário possuir um ambiente de testes que será utilizado para a execução, elaboração de relatórios e finalização dos testes. Este ambiente deverá possuir as ferramentas necessárias para a execução dos testes e a emissão do relatório de resultados dos testes. As ferramentas à ser utilizadas devem ser definidas pela organização.

### 3. Testes Unitários

#### 3.1 Questões de Risco

Os riscos durante a execução dos testes podem ser consultados [clicando neste link]().

#### 3.2 Itens que serão testados e não testados

|ID. Teste|Item para teste | Descrição do Teste | Data do Teste | Responsabilidade| 
|---------|----------------|--------------------|---------------|-----------------|
|TU01 | CPF | Método para validação de CPF | A definir | Equipe de teste |
|TU02 | CNH | Método para validação de CNH | A definir | Equipe de teste |
|TU03 | Passaporte | Método para validação de passaporte | A definir | Equipe de teste |
|TU04 | Nome | Método para validação de nome | A definir | Equipe de teste |
|TU05 | Nacionalidade | Método para receber a nacionalidade e definir tipo de documento nacional(CPF/Passaporte) | A definir | Equipe de teste |
|TU06 | CREA | Método para validação do CREA | A definir | Equipe de teste | 
|TU07 | Idade | Método para validação de idade | A definir | Equipe de teste |
|TU08 | Sexo | Método para receber escolha de sexo | A definir | Equipe de teste | 
|TU09 | Reservista | Método para cruzar idade e sexo e validar carteira de reservista | A definir | Equipe de teste |
|TU10 | Experiência | Método para receber experiência e definir salário | A definir | Equipe de teste |
|-|-|-|-|-|

#### 3.3 Abordagem dos testes

Para a execução dos testes unitários deverá ser utilizada uma ferramenta adequada escolhida pela organização. A execução dos testes unitários devem ser automatizados para melhor eficiência da execução e emissão do relatório de resultados. 

#### 3.4 Reguladora de Testes

Os testes unitários deverão ser executados de modo automatizado. 


#### 3.5 Teste com sucesso, critério de falha

| ID. Teste | Sucesso | Falha |
|---| ----------|------|
|-|-|-| 


#### 3.6 Entradas do teste, critério de saída

| ID. Teste | Entrada | Saída|
|-----------|-----------|------|
|-|-|-|

#### 3.7 Entregáveis dos testes 

Deverá ser entregue o relatório de resultado da execução dos testes, contendo informações sobre: 
- Cobertura do Código
- Quantidade de testes com falha
- Quantidade de testes com sucesso 

#### 3.8 Suspensão dos testes, critérios de recomeço 

Os testes unitários serão suspensos ou reescritos caso haja mudança nos critérios de sucesso/falha da execução dos testes. 
O recomeço da execução dos testes deverá ser realizada após a adequação dos critérios de sucesso/falha dos testes.

#### 3.9 Ambiente de Testes, recursos humanos, treinamentos necessários

Para os testes unitários deverá ser utilizado o ambiente para testes automatizados. O responsável pelos testes deverá acompanhar o processo de execução dos testes e ao final da execução emitir o relatório de resultado dos testes.
É necessário treinamento nas ferramentas escolhidas pela organização para que a execução dos testes e a emissão do relatório sejam realizados. 

### 4. Testes de Integração
#### 4.1 Questões de Teste de Risco

Os riscos durante a execução dos testes podem ser consultados [clicando neste link]().

#### 4.2 Itens que serão testados e não testados

|ID. Teste|Item para teste | Descrição do Teste | Data do Teste | Responsabilidade| 
|---------|---------------|---------------------|-------------|--------------------|
|-|-|-|-|-|

#### 4.3 Abordagem dos testes

O teste de integração visa testar componentes/unidades do software quando há a interação entre elas. Para a realização do teste de integração devem ser especificados as unidades do software que serão testadas, para que se possa verificar se quando integradas, os resultados dos testes possuem os valores esperados.

#### 4.4 Reguladora de Testes

O teste de integração deve ser realizado após a execução dos testes unitários e funcionais do sistema, pois a finalidade do teste de integração é a verificação da execução das funcionalidades em conjunto.

#### 4.5 Teste com sucesso, critério de falha

| ID. Teste | Sucesso | Falha |
|---| ----------|------|
|-|-|-| 

#### 4.6 Entradas do teste, critério de saída

| ID. Teste | Entrada | Saída|
|-----------|-----------|------|
|-|-|-|

#### 4.7 Entregáveis dos testes 

Deverá ser entregue o relatório de resultado da execução dos testes, contendo informações sobre: 
- Cobertura do Código
- Quantidade de testes com falha
- Quantidade de testes com sucesso 

#### 4.8 Suspensão dos testes, critérios de recomeço 

O teste de integração será suspenso caso os critérios de sucesso sejam alterados ou se as unidades/módulos/componentes a serem integrados não estão prontos.
Os critérios de recomeço da execução dos testes são: 
- Adequação dos critérios de falha/sucesso dos testes
- Finalização da implementação das unidades que serão testadas

#### 4.9 Ambiente de Testes, recursos humanos, treinamentos necessários

Para a execução do teste de integração deverá ser utilizada uma ferramenta adequada. 
A execução dos testes deve ser realizada pelo responsável pelos testes e que possua treinamento adequado para a execução dos testes. 

###  5. Testes de Aceitação do Usuário
####  5.1 Questões de Teste de Risco

Os riscos durante a execução dos testes podem ser consultados [clicando neste link]().

####  5.2 Itens que serão testados e não testados

|ID. Teste|Item para teste | Descrição do Teste | Data do Teste | Responsabilidade| 
|---------|---------------|---------------------|-------------|--------------------|
|TA01 | paginaInicio.html | Teste para validar a página inicial do sistema | a definir | usuário final |
|TA02 | publicarVagas.html | Teste para validar página de publicação de vagas | a definir | usuário final |
|TA03 | realizarInscricao.html | Teste para validar página de inscrição em um processo seletivo | a definir | usuário final |
|TA04 | recuperaSenha.html | Teste para validar a recuperação de senha de um usuário do sistema | a definir | usuário final |
|TA05 | ReportarResultado.html | Teste para validar a página de envio de resultado aos interessados | a definir | usuário final |
|TA06 | manterUsuario.html | Teste para validar a página de atualização de informações dos usuários | a definir | usuário final |
|TA07| agendarEntrevista.html | Teste para validar página de agendamento de entrevistas | a definir | usuário final |
|TA08 | avaliarCandidatos.html | Teste para validar página de avaliação de candidatos pelo analista de RH | a definir | usuário final |
|TA09 | confirmarAgendamentoEntrevista.html | Teste para validar para de confirmação de agendamento de entrevistas com candidatos | a definir | usuário final |
|TA10| consultarEndereco.html | Teste para validação de página que realiza consulta de endereços de um candidato | a definir | usuário final |
|TA11| consultarInscricao.html | Teste para validação da página de consulta de inscrição em processo seletivo | a definir | usuário final |
| TA12 | consultarProcessoSeletivo.html | Teste para validação de página de consulta de processos seletivos | a definir| usuário final |
|TA13 | consultarVagas.html | Teste para validação de página de consulta de vagas abertas em processos seletivos | a definir | usuário final |
|TA14| entrevistarCandidato.html | Teste para validação de página de entrevistas a candidatos | a definir | usuário final | 
|TA15 | enviarEmail.html | Teste para validação de página de envio de e-mail de resultados de processos | a definir | usuário final |
|TA16 | login.html | Teste para validação de página de autenticação de usuários no sistema | a definir | usuário final |
|TA17 | manterUsuario.html | Teste para validação de página que realiza a atualização de dados de usuários | a definir | usuário final | 

####  5.3 Abordagem dos testes

Os testes de aceitação do usuário serão executados pelos usuários finais do software. O relatório de resultado dos testes será elaborado de acordo com a aceitação e aprovação do usuário. Este teste visa a validação das funcionalidades do software.

####  5.4 Reguladora de Testes

Os testes serão realizados no ambiente real de uso do usuário final.

####  5.5 Teste com sucesso, critério de falha

O resultado dos testes serão adicionados ao relatório de resultado dos testes definido no item 5.7.

####  5.6 Entradas do teste, critério de saída

O resultado dos testes serão adicionados ao relatório de resultado dos testes definido no item 5.7.

####  5.7 Entregáveis dos testes 

Os resultados testes de aceitação do usuário deverão ser adicionados ao relatório de resultados, com os resultados levantados pelo usuário sobre a validação das funcionalidades do software.

####  5.8 Suspensão dos testes, critérios de recomeço 

Os testes serão suspensos caso o usuário não queira realizar os testes. Os critérios para o recomeço dos testes consiste em utilizar outro usuário para a realização dos testes.

####  5.9 Ambiente de Testes, recursos humanos, treinamentos necessários

O ambiente de teste deve ser a máquina que será utilizada pelo usuário final, para que os testes de aceitação sejam realizados de acordo com o planejamento.

### 6 Aprovação do Plano de Teste

A aprovação do Documento do Plano de Testes foi realizada por: 

|Nome | Data | Aprovação |
|-----|-----|--------------|
| Rony Nogueira | 20/07/2016 | Aprovo. |
| Augusto César | 20/07/2016 | Aprovo. |
| Márcio Flores | 20/07/2016 | Aprovo. | 
| Dumon Magalhães | 20/07/2016| Aprovo. |

### 7 Referências

As referências para a elaboração do Documento do Plano de Testes pode ser encontrada no repositório do projeto, [clicando aqui](https://github.com/Campusero123/VVS-GRUPO8/).
