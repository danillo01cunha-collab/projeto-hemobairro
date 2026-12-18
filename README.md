🩸 HEMOBAIRRO
Tecnologia que aproxima doadores e facilita a doação de sangue

📌 1. Definição

O HEMOBAIRRO é um projeto acadêmico de desenvolvimento de sistemas que busca facilitar o acesso à doação de sangue, aproximando os doadores das oportunidades de coleta.

A proposta é utilizar a tecnologia para identificar regiões com maior concentração de pessoas interessadas em doar sangue, contribuindo para o planejamento de mutirões e campanhas de doação.

O projeto tem como foco inicial Natal/RN e a Região Metropolitana, buscando contribuir para a conscientização sobre a importância da doação de sangue e para a redução do risco de desabastecimento dos estoques.

🎯 2. Sobre o projeto

O HEMOBAIRRO surgiu da necessidade de tornar a doação de sangue mais acessível à população.

Muitas pessoas possuem interesse em doar, mas encontram dificuldades relacionadas à distância dos hemocentros, ao deslocamento e à falta de informações sobre oportunidades de doação.

Pensando nisso, o projeto propõe uma plataforma digital que permita:

Cadastrar pessoas interessadas em doar sangue.
Identificar bairros com maior concentração de interessados.
Divulgar informações sobre doação de sangue.
Apoiar o planejamento de campanhas e mutirões.
Facilitar a comunicação sobre oportunidades de doação.

Importante: O HEMOBAIRRO não substitui os hemocentros nem realiza a coleta de sangue. Sua finalidade é apoiar a aproximação entre potenciais doadores e ações de doação.

🔗 3. Planilha de links do projeto

Esta tabela centraliza os principais recursos utilizados durante o desenvolvimento.

Plataforma	Finalidade	Link
GitHub	Armazenamento e versionamento do código	https://github.com/danillo01cunha-collab/projeto-hemobairro
Figma	Protótipos e planejamento das interfaces	A adicionar
Trello ou GitHub Projects	Organização das tarefas	A definir
Documentação	Requisitos e materiais do projeto	A adicionar
Plataforma publicada	Acesso à versão de demonstração	Ainda não disponível

Os links pendentes serão adicionados conforme o desenvolvimento avançar.

🚀 4. O que estamos construindo (MVP)

O MVP (Produto Mínimo Viável) será a primeira versão funcional do HEMOBAIRRO.

Seu objetivo é validar as principais funcionalidades da plataforma antes da implementação de recursos mais avançados.

Funcionalidades previstas

1. Página inicial

Apresentação do HEMOBAIRRO.
Explicação sobre a importância da doação.
Acesso às principais funcionalidades.

2. Formulário de interesse

Cadastro de pessoas interessadas em doar.
Identificação do bairro e município.
Registro das informações necessárias ao planejamento de ações.

3. Identificação de demanda

Contagem de interessados por bairro.
Organização das informações por região.
Apoio à identificação de locais com potencial para mutirões.

4. Área informativa

Orientações gerais sobre doação de sangue.
Informações sobre campanhas.
Divulgação de oportunidades de doação.

5. Visualização administrativa (proposta)

Consulta a dados agregados dos interessados.
Identificação das regiões com maior demanda.
Apoio ao planejamento de futuras ações.

O MVP será desenvolvido gradualmente, priorizando as funcionalidades essenciais.

💻 5. Tecnologias que iremos utilizar

As tecnologias propostas para o desenvolvimento são:

Tecnologia	Finalidade
HTML5	Estrutura das páginas
CSS3	Estilização e responsividade
JavaScript	Interatividade e validações
React	Construção das interfaces, caso adotado
Node.js	Desenvolvimento do backend, caso necessário
Banco de dados	Armazenamento das informações, com tecnologia a definir
Git	Controle de versões
GitHub	Colaboração e armazenamento do código
Visual Studio Code	Ambiente de desenvolvimento
Figma	Prototipação e planejamento visual

A escolha definitiva das tecnologias será realizada de acordo com as necessidades e a evolução do projeto.

📥 6. Como baixar os arquivos atualizados do projeto

Para obter os arquivos do HEMOBAIRRO, siga as instruções.

Primeira vez

Passo 1: Instale o Git no computador.

Passo 2: Abra o Visual Studio Code.

Passo 3: Abra o terminal e execute:

git clone https://github.com/danillo01cunha-collab/projeto-hemobairro.git

Passo 4: Entre na pasta do projeto:

cd projeto-hemobairro

Passo 5: Abra a pasta no VS Code:

code .
Para atualizar os arquivos

Caso já tenha o projeto no computador, entre na pasta e execute:

git switch principal
git pull origin principal

Esses comandos atualizam a branch principal local com as alterações disponíveis no GitHub.

Atenção: Antes de atualizar, salve ou organize suas alterações locais para evitar conflitos.

📂 7. Estrutura do projeto

A estrutura inicial sugerida para o desenvolvimento é:

projeto-hemobairro/
│
├── README.md
│
├── docs/
│   ├── requisitos/
│   └── prototipos/
│
├── frontend/
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── assets/
│
├── backend/
│
└── tests/
Organização
README.md: documentação principal.
docs: requisitos e documentação.
frontend: páginas e interfaces.
backend: lógica de servidor e integração com dados.
tests: testes do sistema.

Essa estrutura é uma proposta e poderá ser adaptada conforme as tecnologias escolhidas.

📝 8. Regras do formulário

O formulário deverá seguir regras para garantir a qualidade das informações.

Apresentar apenas campos necessários à finalidade do cadastro.
Informar claramente o objetivo da coleta de dados.
Validar os campos obrigatórios.
Verificar o formato dos dados informados.
Evitar cadastros duplicados quando tecnicamente possível.
Exibir mensagens claras quando houver erros.
Permitir a correção das informações antes do envio.
Não solicitar informações médicas desnecessárias.
Informar que o cadastro de interesse não representa agendamento nem confirmação de aptidão para doar.
Disponibilizar informações sobre privacidade e tratamento dos dados.
🔒 9. Cuidados com dados (LGPD)

O HEMOBAIRRO deverá considerar a Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018).

Para proteger as informações dos usuários, serão adotadas as seguintes diretrizes:

Coletar somente os dados necessários.
Explicar a finalidade da coleta.
Definir uma base legal adequada para o tratamento.
Restringir o acesso aos dados pessoais.
Evitar divulgar informações individuais.
Utilizar dados agregados nos relatórios por bairro.
Implementar medidas de segurança.
Estabelecer procedimentos para correção e exclusão de dados, conforme os direitos aplicáveis.
Não publicar informações pessoais no GitHub.

Atenção: Informações relacionadas à saúde podem ser consideradas dados pessoais sensíveis e exigem cuidados adicionais.

Durante o desenvolvimento, os testes deverão utilizar preferencialmente dados fictícios.

♿ 10. Acessibilidade (Meta)

O HEMOBAIRRO terá como meta oferecer uma experiência acessível para diferentes públicos.

A referência proposta será o padrão WCAG 2.2, nível AA.

Metas de acessibilidade
Utilizar textos claros e objetivos.
Garantir contraste adequado entre textos e fundos.
Permitir navegação pelo teclado.
Identificar corretamente os campos dos formulários.
Apresentar mensagens de erro compreensíveis.
Utilizar textos alternativos em imagens informativas.
Criar interfaces adaptáveis a celulares, tablets e computadores.
Evitar que informações dependam exclusivamente de cores.

A acessibilidade será considerada durante a criação e os testes das interfaces.

🌿 11. Como trabalhamos no Git

O Git e o GitHub serão utilizados para organizar o desenvolvimento colaborativo.

Branches

As branches permitem desenvolver funcionalidades sem modificar diretamente a versão principal.

Padrão proposto:

Branch	Finalidade
principal	Versão principal do projeto
feature/nome	Desenvolvimento de funcionalidades
fix/nome	Correção de problemas
docs/nome	Atualização da documentação

Exemplo:

git switch -c feature/formulario-cadastro
Commits

Os commits registram alterações realizadas no projeto.

Padrão recomendado:

feat: nova funcionalidade.
fix: correção de erro.
docs: alteração na documentação.
style: alteração visual ou formatação.
refactor: reorganização do código.
test: inclusão ou atualização de testes.

Exemplo:

git add .
git commit -m "feat: cria formulario de interesse"
Pull Requests

As Pull Requests serão utilizadas para revisar alterações antes de integrá-las à branch principal.

Fluxo de trabalho:

Atualizar a branch principal.
Criar uma branch para a tarefa.
Desenvolver a funcionalidade.
Testar as alterações.
Realizar os commits.
Enviar a branch ao GitHub.
Abrir uma Pull Request.
Solicitar revisão do outro integrante.
Corrigir possíveis problemas.
Integrar as alterações após aprovação.
Regras de colaboração
Evitar alterações diretas na branch principal.
Utilizar nomes claros nas branches.
Escrever mensagens de commit objetivas.
Revisar o código antes da integração.
Comunicar mudanças importantes à equipe.
Não enviar senhas, tokens ou dados pessoais ao repositório.
✅ 12. Definição de Pronto (Definition of Done)

Uma tarefa será considerada concluída quando atender aos seguintes critérios:

A funcionalidade solicitada foi implementada.
O código está organizado e compreensível.
Os requisitos da tarefa foram atendidos.
Foram realizados os testes necessários.
Não existem erros conhecidos que impeçam o uso previsto.
A interface funciona nos dispositivos definidos para teste.
Os critérios de acessibilidade aplicáveis foram verificados.
Os cuidados de privacidade e segurança foram observados.
As alterações foram registradas no Git.
A Pull Request foi revisada e aprovada.
A documentação foi atualizada quando necessário.

Uma funcionalidade somente será considerada pronta quando estiver implementada, testada e aprovada pela equipe.

👥 13. Equipe HEMOBAIRRO

O projeto será desenvolvido por dois integrantes, com responsabilidades distribuídas para facilitar a organização das atividades.

Distribuição proposta de funções
Nome	Papel	Procure para
Danillo Cunha	Product Owner e Desenvolvedor	Definição de prioridades, requisitos, funcionalidades e desenvolvimento do sistema.
Ryan da Silva Alves	Scrum Master e Desenvolvedor	Organização das tarefas, acompanhamento do desenvolvimento, Git/GitHub, integração e apoio técnico.
Responsabilidades

Danillo Cunha | Product Owner e Desenvolvedor

Responsável por organizar as necessidades do produto, definir prioridades e acompanhar se as funcionalidades atendem aos objetivos do HEMOBAIRRO. Também participa da implementação e dos testes.

Ryan da Silva Alves | Scrum Master e Desenvolvedor

Responsável por facilitar a organização do trabalho, acompanhar as tarefas e ajudar a resolver impedimentos. Também participa da programação, da documentação, dos testes e da integração das alterações.

Observação: Como a equipe possui apenas dois integrantes, ambos poderão colaborar em diferentes atividades, independentemente da função principal.

🩸 14. Considerações finais

O HEMOBAIRRO busca utilizar a tecnologia para aproximar pessoas interessadas em doar sangue das oportunidades de doação.

Por meio de uma plataforma digital, o projeto pretende facilitar o registro de interessados, identificar regiões com potencial para campanhas e apoiar o planejamento de ações de coleta.

O desenvolvimento será realizado de forma colaborativa, utilizando boas práticas de programação, organização de tarefas, versionamento, acessibilidade e proteção de dados.


HEMOBAIRRO: aproximando pessoas, facilitando a doação e incentivando a solidariedade.
