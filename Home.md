
<img src="https://github.com/user-attachments/assets/3b16ca1e-10bb-4fe4-9aa4-21d832463646" alt="C:\Users\SAUL\Downloads\PROBLEM REPORT.png" width="280"/>



# *Resolução de Problema de PCS*

## *Levantamento de Requisitos*

*DOCUMENTO X-0001*
*NOME DO ANALISTA*
*ÚLTIMA ATUALIZAÇÃO: 00/12/2024*

*CONTROLE DE MUDANÇA E VERSÃO*
|Versão|Data|Mudança|
|------|----|-------|
|00.01|25/OUT/2024|Criação da Documentação.|
|00.02|01/OUT/2024|Registro dos Requisitos.|
|00.03|22/NOV/2024|Revisão dos Requisitos com Clientes.|
|00.04|29/NOV/2024|Registro de dados de pequisa.|
|00.05|06/DEZ/2024|Registro dos de dados.|
|00.06|13/DEZ/2024|Verificação de andamento de design.|
|00.07|20/DEZ/2024|Análise e formatação do Documento.|
|00.08|08/DEZ/2024|Avaliação de correção de dados.|
|00.09|10/JAN/2025|Acréscimo de informação.|
|00.10|17/JAN/2025|Estudo de teste da aplicação com analise dos erros e correção.|


*Responsável*
|Nome|Função|E-mail|
|----|------|------|
|KELVIN KAWAN DO NASCIMENTO SILVA|Back end|caang.2023119minf0016@aluno.ifpi.edu.br|
|GABRIEL FEITOSA SILVA MATOS|Front end|caang.2023119minf0029@aluno.ifpi.edu.br|
|SARA RAQUEL SOUSA MORAIS|Analista|caang.2023119minf0001@aluno.ifpi.edu.br|
|SAUL DOUGLAS DE SOUSA|BACK END 2|caang.2023119minf0015@aluno.ifpi.edu.br|


***1. Visão Geral do Produto***

*O Produto em questão será uma aplicação mobile (Tec Help IFPI) que servirá para Resolver problemas e defeitos que os computadores apresentarem, nos Institutos Federais do Piauí - PI.*

***1.1 Situação atual***

*O único meio de comunicação é presencial,mas nem sempre encontramos os técnicos.*

***1.2 Situação proposta***

*Criar um aplicativo Mobile para enviar uma solicitação para averiguar e solucionar os problemas e uma aplicação WEB para receber as solicitações de problemas enviadas pelos os usuários.*

***2. Premissas***

*O sistema permitirá que  o usuário (aluno, Professor), que esteja cadastrado no Campus possa solicitar o atendimento para solucionar o problema das máquinas. Somente o técnico poderá retirar a permissão de quem está pedindo a solicitação para resolução das máquinas que  estão cadastrado no Campus.*

***3. Restrições***

*O sistema só permitirá que os usuários sejam pessoas cadastradas e ativas no Campus em questão.*

***4. Requisitos Funcionais***

# *RF. 1: Cadastro de Usuario*

***Descrição:** Somente o moderador do site poderá alterar os dados das
estrutura do sistema.*

***Entrada:** E_mail e Senha.*

***Processo:** O cadastro será incluído no banco de dados.*

***Saída**: Mensagem de confirmação bem sucedido do cadastro caso tenha
sido efetuado com sucesso, senão, mensagem de erro.*

# *• RF. 2: Modificação de Cadastrado de Usuário*

***Descrição:** O usuário entra com o campo onde ele deseja modificar e o modifica.*

***Entrada:** Campo desejado e o novo dado, senha.*

***Saída:** Mensagem de confirmação bem sucedido da modificação do cadastro
caso tenha sido efetuado com sucesso, senão, mensagem de erro.*

# *• RF 3: Exclusão do Cadastro de Usuário*

***Descrição:** O moderador do site poderá excluir o cadastro dos usuários.*

***Entrada:** Nome de usuário*

***Processo:** O sistema verifica se o usuário é cadastrado, se for o usuário é*

*excluído.*

***Saída:** Mensagem de confirmação bem sucedido da exclusão do cadastro
caso tenha sido efetuado com sucesso, senão, mensagem de erro.*

# *• RF. 4: Inserção de Documentos*

***Descrição:** Os usuários cadastrados podem inserir documentos com suas
descrições.*

***Entrada:** Autor(es), título, palavras-chaves, resumo, local de aplicação,
upload dos documentos.*

***Processo:** O sistema insere todos esses dados no no banco de dados.*

# *• RF.5: Modificação de Documento*

***Descrição:** O usuário não pode fazer alteração na descrição do
documento.*

***Entrada:** Campo desejado e o novo dado.?*
***Processo:** Atualização da descrição do documento no banco de dados.*

***Saída:** Mensagem de confirmação bem sucedido da modificação caso tenha
sido efetuado com sucesso, senão, mensagem de erro.*

# *• RF. 6: Exclusão de Documento*

***Descrição:** O moderador pode efetuar a exclusão de documentos.*

***Entrada:** Título Processo: O sistema busca o título no banco de dados, caso
ele encontre ele exclui o documento.*

*Saída: Mensagem de confirmação bem sucedido da exclusão do documento
caso tenha sido efetuado com sucesso, senão, mensagem de erro.*

# *• RF. 7: Consulta e Resgate de Documentos*

***Descrição:** O usuário não pode buscar um determinado documento de sua
escolha através de qualquer campo.*

***Entrada:** Campo não será disponível para o usuário (autor, título,
palavra-chave ou local de aplicação) ao qual o usuário deseja fazer a busca
e o parâmetro de busca.*

***Processo:** O sistema busca os documentos referentes ao parâmetro de
busca e retorna ao usuário.*

***Saída:** Os documentos referentes à busca e o link para se efetuar o
download, senão mensagem de que não foi encontrado nenhum documento.*

![Diagrama Resolucoes de Pcs  drawio](https://github.com/user-attachments/assets/e91e487a-31b8-4c6e-82db-3d671c1cd8d2)
