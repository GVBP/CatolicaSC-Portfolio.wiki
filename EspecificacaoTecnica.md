# 2. Especificação Técnica

Essa aplicação abordará uma arquitetura geral monolítica, utilizando como tecnologia o NextJS<sup>[17]</sup>, que é um um framework React com foco em produção e eficiência criado e mantido pelos engenheiros da Vercel<sup>[29]</sup>. A representação de design segue o modelo C4, com as três principais camadas, contexto, contêiner e componentes sendo representadas nesse documento, na seção [2.2.3. Modelos C4](https://github.com/GVBP/CatolicaSC-Portfolio/wiki/EspecificacaoTecnica#223-modelos-c4).

---

<details open>
<summary><h1>2.1. Requisitos de Software</h1></summary>

A seção de Requisitos de Software mostra os elementos funcionais e não-funcionais que compõem o software. Estes requisitos são essenciais para garantir que a aplicação atenda às necessidades dos usuários. O diagrama de caso de uso é abordado na seção [2.1.2. Representação dos Requisitos](https://github.com/GVBP/CatolicaSC-Portfolio/wiki/EspecificacaoTecnica#212-representação-dos-requisitos).

## 2.1.1. Lista de Requisitos

### Requisitos Funcionais (RF):

> **Autenticação e Gerenciamento (RF1)**: O sistema deve permitir que o cliente realize login e logout de forma segura, garantindo a validação de credenciais, gerenciamento de sessão e proteção do acesso às funcionalidades do sistema.
>
> **Dashboard Financeira (RF2)**: O sistema deve apresentar uma dashboard com relatórios gráficos interativos, detalhando receitas, despesas e investimentos dos usuários. Os relatórios devem ser gerados para períodos definidos, como mensal, facilitando a análise financeira.
>
> **Insights Financeiros com IA (RF3)**: A dashboard deve fornecer insights financeiros personalizados, gerados por meio da integração com o sistema Gemini. Esses insights devem ser baseados nos registros de transações e oferecer recomendações úteis para o cliente.
>
> **Controle de Transações (RF4)**: O sistema deve permitir que o cliente registre, edite e exclua transações financeiras. As transações devem ser classificadas como receitas, despesas ou investimentos e apresentar informações detalhadas, como data, categoria, descrição e valor.
>
> **Controle de Assinatura (RF5)**: O sistema deve possibilitar que o cliente visualize o status atual de sua assinatura, realize a compra, alterações ou o cancelamento. Durante o processo de pagamento, o cliente deve ser redirecionado para a página de checkout segura do Stripe.
>
> **Processamento de Pagamento com Stripe (RF6)**: O sistema deve integrar-se ao Stripe utilizando webhooks para garantir a sincronização em tempo real dos pagamentos ou cancelamento das assinaturas. Após o processamento, deve atualizar automaticamente o status da assinatura no serviço Clerk.

### Requisitos Não-Funcionais (RNF):

> **Segurança (RNF1)**: O sistema deve assegurar acesso seguro aos usuários utilizando o Clerk como serviço externo principal, implementando autenticação robusta e protegendo dados sensíveis durante o processo de login e em todas as interações com a aplicação.
>
> **Usabilidade (RNF2)**: O sistema deve proporcionar uma interface de usuário intuitiva e amigável, garantindo uma navegação simples e eficiente, minimizando a curva de aprendizado e facilitando o uso para todos os perfis de usuários.
>
> **Desempenho (RNF3)**: O sistema deve apresentar um desempenho otimizado, garantindo respostas rápidas para todas as operações realizadas pelos usuários, com tempo de resposta mínimo para as requisições mais comuns.
>
> **Manutenção (RNF4)**: O sistema deve ser projetado para ser fácil de manter e atualizar, com processos bem definidos para corrigir bugs, implementar novos recursos e assegurar a compatibilidade com as atualizações de sistemas operacionais e navegadores.
>
> **Linguagens de Programação (RNF5)**: O sistema deve ser desenvolvido utilizando Next.js como framework principal, garantindo que tanto a interface do usuário quanto a lógica de negócios sejam implementadas de maneira eficiente tanto no lado do cliente quanto no lado do servidor.
>
> **Banco de Dados (RNF6)**: O sistema deve utilizar PostgreSQL como seu banco de dados principal para o armazenamento e gerenciamento de dados, garantindo a integridade e a performance adequadas para o volume de informações tratadas.
>
> **Integração com Serviços Externos (RNF7)**: O sistema deve integrar-se perfeitamente com os serviços externos Clerk, Stripe e Gemini, assegurando a troca de dados e a manutenção da integridade das operações entre os sistemas.

## 2.1.2. Representação dos Requisitos

Nesta seção, é abordado a representação dos Requisitos Funcionais (RFs) por meio de um Diagrama de Casos de Uso (UML) para o aplicativo SmartFin. Este diagrama fornecerá uma visão geral das principais funcionalidades que o sistema oferecerá aos usuários, permitindo uma compreensão clara das interações entre o usuário e o sistema.

### Diagrama de Caso de Uso:

<!-- Continuar: Implementar os 2UC's -->

O diagrama de caso de uso está dividido em 3UC's.

<div align="center">

![Figura 1: Caso de Uso do Clerk, Dashboard e Gemini](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/uc_clerk_dashboard_gemini.png)

_Figura 1: Caso de Uso do Clerk, Dashboard e Gemini_

</div>

A **Figura 1**, apresenta uma visão parcial dos requisitos funcionais do sistema SmartFin. O sistema permite que o cliente realize login e logout de maneira segura por meio do serviço de **integração com o Clerk**, garantindo a validação de credenciais e o gerenciamento de sessão para um acesso protegido às suas informações financeiras.

Na interface principal, a **Dashboard Financeira** oferece relatórios gráficos interativos, proporcionando ao usuário uma visão detalhada de suas receitas, despesas e investimentos em períodos específicos, como mensal, facilitando a análise financeira e a tomada de decisões. Além disso, a dashboard também oferece **Insights Financeiros** personalizados, gerados pela integração com o sistema Gemini, que fornece recomendações baseadas nas transações registradas, ajudando o usuário a otimizar sua gestão financeira. No entanto, para que essas funcionalidades operem de forma eficaz, é indispensável o registro das transações por meio da funcionalidade de **Controle de Transações**.

<div align="center">

![Figura 2: Caso de Uso do Clerk, Transações e Assinatura](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/uc_clerk_transacaoes_assinatura.png)

_Figura 2: Caso de Uso do Clerk, Transações e Assinatura_

</div>

A **Figura 2**, apresenta uma visão parcial dos requisitos funcionais do sistema SmartFin. O sistema permite que o cliente realize login e logout de maneira segura por meio do serviço de **integração com o Clerk**, garantindo a validação de credenciais e o gerenciamento de sessão para um acesso protegido às suas informações financeiras.

Para o **Controle de Transações**, o sistema permite que o cliente registre, edite e exclua transações financeiras, categorizadas como receitas, despesas ou investimentos, com detalhes como data, categoria, descrição e valor, proporcionando um controle completo sobre seus lançamentos financeiros. O **Controle de Assinatura** permite que o cliente visualize o status da sua assinatura, faça compras, alterações ou cancelamentos, sendo redirecionado para o checkout seguro do Stripe durante o processo de pagamento.

<div align="center">

![Figura 3: Caso de Uso do Clerk, Pagamento](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/uc_clerk_pagamento.png)

_Figura 3: Caso de Uso do Clerk, Pagamento_

</div>

A **Figura 3**, apresenta uma visão parcial dos requisitos funcionais do sistema SmartFin. O sistema permite que o cliente realize login e logout de maneira segura por meio do serviço de **integração com o Clerk**, garantindo a validação de credenciais e o gerenciamento de sessão para um acesso protegido às suas informações financeiras.

Por fim, o **Processamento de Pagamento com Stripe** garante que as transações de pagamento sejam realizadas de maneira segura e eficiente, utilizando webhooks para assegurar a sincronização em tempo real do status da assinatura, com a atualização automática das informações no serviço Clerk após a confirmação do pagamento ou cancelamento.

</details>

---

<details open>
<summary><h1>2.2. Considerações de Design</h1></summary>

Nesta seção, é explorado as considerações de design que guiarão o desenvolvimento do aplicativo SmartFin, além disso, terá aspectos relacionados à usabilidade, experiência do usuário, arquitetura de software e design visual. O banco será disponibilizado via cloud por meio da plataforma NeonDB<sup>[16]</sup>.

## 2.2.1. Visão Inicial da Arquitetura

<div align="center">

![Figura 4: Visão Arquitetura Simples](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/visao_arquitetura_simples.png)

_Figura 4: Visão Arquitetura Simples_

</div>

A **Figura 4** apresenta uma visão simplificada da arquitetura inicial do sistema SmartFin. Nesse modelo, o cliente interage com o sistema através de um navegador, enviando requisições à aplicação com o objetivo de acessar suas funcionalidades.

A aplicação, estruturada de forma monolítica, processa essas requisições de maneira integrada, atendendo às necessidades do usuário dentro do escopo das funcionalidades disponíveis. Para isso, a aplicação é composta por componentes organizados em três camadas principais, que trabalham de forma colaborativa:

- **camada de interface gráfica (frontend)**: responsável pela interação direta com o usuário, implementando a interface visual e algumas regras de negócio executadas diretamente no navegador, utilizando tecnologias como HTML e JavaScript.
- **camada de serviço (backend)**: conecta a aplicação a serviços internos e externos, intermediando as requisições entre o frontend e os sistemas ou módulos que suportam as funcionalidades da aplicação.
- **camada de acesso aos dados (persistência)**: representa o banco de dados, onde todas as informações do sistema são armazenadas e recuperadas conforme necessário para suportar as operações da aplicação.

## 2.2.2. Padrões de Arquitetura

Nesta seção, é apresentado os padrões de arquitetura selecionados para orientar o desenvolvimento do aplicativo SmartFin.

- RESTful APIs;
- Single Page Application (SPA);
- Aplicação Monolítica.

## 2.2.3. Modelos C4

Os modelos C4<sup>[2]</sup> (Context, Containers, Components, Code) oferecem uma estrutura robusta para detalhar a arquitetura de um sistema em diferentes níveis de abstração.

### Contexto (Context) - Nível 1:

<div align="center">

![Figura 5: Modelo C4 (Context)](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4Contexto.png)

_Figura 5: Modelo C4 (Context)_

</div>

A **Figura 5** apresenta o diagrama de contexto do sistema SmartFin, destacando os principais atores externos e suas respectivas interações com o sistema. Os elementos identificados são:

- **cliente (pessoa)**: o usuário final que utiliza um navegador web para acessar o SmartFin. Para interagir com o sistema, o cliente deve possuir uma conta de acesso, podendo registrar e acompanhar despesas, receitas e investimentos, além de visualizar relatórios financeiros.
- **controle financeiro pessoal (aplicação)**: no centro do diagrama, representa o núcleo do SmartFin, responsável por processar todas as requisições dos usuários. Ele permite registrar transações financeiras e acessar relatórios personalizados.
- **integração com clerk (sistema)**: gerencia a autenticação e o controle de contas dos usuários, garantindo um acesso seguro e confiável.
- **integração com stripe (sistema)**: possibilita o gerenciamento de pagamentos e assinaturas, oferecendo suporte ao modelo de serviços premium do SmartFin.
- **integração com gemini (sistema)**: fornece insights financeiros personalizados com base nos dados do cliente, auxiliando na tomada de decisões e no planejamento financeiro.

### Contêineres (Containers) - Nível 2:

<div align="center">

![Figura 6: Modelo C4 (Containers)](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ConteinerWeb.png)

_Figura 6: Modelo C4 (Containers)_

</div>

A **Figura 6** apresenta o diagrama de contêineres do sistema financeiro pessoal SmartFin, detalhando sua arquitetura interna e as interações entre os principais contêineres. Os componentes destacados são:

- **cliente (pessoa)**: o usuário final do sistema, que interage por meio de uma aplicação de página única. O cliente possui uma conta de acesso que permite registrar e acompanhar despesas, receitas e investimentos, além de visualizar relatórios financeiros personalizados.
- **aplicação de página única (frontend)**: o frontend do sistema, implementado como uma Single Page Application (SPA), oferece uma interface gráfica intuitiva. Ele permite que o cliente envie requisições à aplicação principal e receba dados para exibição, como gráficos e relatórios financeiros.
- **aplicação (backend)**: desenvolvida com Next.js, é o núcleo da lógica de negócios do sistema. Este componente processa as requisições do frontend, gerencia as regras de negócio, coordena interações com o banco de dados e integrações com serviços externos.
- **base de dados**: utilizando PostgreSQL, armazena todos os dados do sistema, como informações de usuários, transações financeiras e configurações. Esse componente é responsável por garantir persistência e consistência de dados.
- **integração com clerk**: responsável por gerenciar a autenticação de usuários e o controle de acesso, garantindo uma experiência de login segura e eficiente.
- **integração com stripe**: encarregado do gerenciamento de pagamentos e assinaturas, possibilitando ao cliente acessar serviços premium e controlar a assinatura do sistema.
- **integração com gemini**: provê insights financeiros personalizados, com base nos dados do usuário, auxiliando na tomada de decisões financeiras mais assertivas.

### Componentes (Components) - Nível 3:

O diagrama de componentes ilustra como um contêiner é formado por diferentes componentes, indicando suas responsabilidades individuais e detalhes específicos de tecnologia ou implementação. As figuras 7, 8, 9 e 10 a seguir são representações detalhadas, divididas em partes, do contêiner Aplicação.

<div align="center">

![Figura 7: Modelo C4 (Components) - Parte 1 - Login](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ComponenteLogin.png)

_Figura 7: Modelo C4 (Components) - Parte 1 - Login_

</div>

A **Figura 7** detalha a funcionalidade de Login, ilustrando a interação entre os principais componentes envolvidos no processo de autenticação dos usuários. Os elementos descritos são:

- **aplicativo de página única (frontend)**: o frontend do sistema, implementado como uma Single Page Application (SPA), oferece a interface gráfica que permite ao cliente inserir suas credenciais. As requisições geradas no navegador são enviadas ao backend, e as respostas, como mensagens de erro ou sucesso, são exibidas ao usuário.
- **sign-in controller (backend)**: desenvolvido em JavaScript, este controlador recebe e processa as credenciais de login enviadas pelo frontend. Ele é responsável por validar as informações e autenticar o usuário, concedendo acesso ao sistema caso as credenciais estejam corretas.
- **integração com clerk (sistema externo)**: atua como um serviço de autenticação externo, responsável por validar as credenciais, gerenciar contas de usuários e fornecer tokens ou informações adicionais para concluir o processo de login de forma segura.

<div align="center">

![Figura 8: Modelo C4 (Components) - Parte 2 - Dashboard](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ComponenteDashboard.png)

_Figura 8: Modelo C4 (Components) - Parte 2 - Dashboard_

</div>

A **Figura 8** detalha a funcionalidade da Dashboard, descrevendo os componentes envolvidos na geração e exibição de relatórios gráficos e insights financeiros. Os elementos identificados são:

- **aplicativo de página única (frontend)**: o frontend do sistema, implementado como uma Single Page Application (SPA), oferece uma interface gráfica intuitiva para o cliente. Ele envia requisições ao backend para obter dados financeiros e exibir relatórios gráficos, gráficos interativos e insights personalizados.
- **dashboard controller (backend)**: desenvolvido em JavaScript, este controlador gerencia as requisições do frontend para exibir relatórios. Ele valida as solicitações dos usuários, coordena a obtenção de dados da base de dados e pode acionar a integração com um modelo de IA para gerar análises avançadas das transações realizadas no período selecionado.
- **base de dados**: utilizando PostgreSQL, armazena informações sobre receitas, despesas, investimentos e outros dados financeiros necessários para a geração de relatórios. Este componente é consultado para leitura e escrita de dados, sendo essencial para alimentar a dashboard.
- **integração com gemini (sistema externo)**: um serviço de análise avançada que retorna insights personalizados com base nas transações mensais do cliente. Esses insights são apresentados na dashboard como recomendações ou padrões financeiros relevantes.

<div align="center">

![Figura 9: Modelo C4 (Components) - Parte 3 - Transações](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ComponenteTransacoes.png)

_Figura 9: Modelo C4 (Components) - Parte 3 - Transações_

</div>

A **Figura 9** descreve a funcionalidade de Transações, detalhando o fluxo de registro e visualização de receitas, despesas e investimentos no sistema. Os componentes envolvidos são:

- **aplicativo de página única (frontend)**: o frontend do sistema, implementado como uma Single Page Application (SPA), oferece ao cliente uma interface gráfica para registrar e visualizar transações financeiras. Por meio do navegador, o cliente envia requisições ao backend e recebe respostas para exibir informações atualizadas.
- **transações controller (backend)**: desenvolvido em JavaScript, este controlador gerencia as solicitações para registrar transações. Ele valida os dados enviados pelo frontend, como o tipo de transação (despesa, receita ou investimento), e os encaminha para armazenamento na base de dados. Além disso, pode retornar informações para confirmar ou exibir os registros.
- **base de dados**: utilizando PostgreSQL, este componente armazena todas as informações de transações financeiras dos usuários, como receitas, despesas e investimentos. Ele é acessado pelo Transações Controller para gravar novas entradas ou buscar dados para exibição no frontend.

<div align="center">

![Figura 10: Modelo C4 (Components) - Parte 4 - Assinaturas](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ComponenteAssinatura.png)

_Figura 10: Modelo C4 (Components) - Parte 4 - Assinaturas_

</div>

A **Figura 10** descreve a funcionalidade de Assinatura, detalhando a interação entre os componentes responsáveis pelo gerenciamento e pagamento das assinaturas dos usuários no sistema. Os componentes destacados são:

- **aplicativo de página única (frontend)**: implementado como uma Single Page Application (SPA), este componente oferece ao cliente uma interface gráfica intuitiva para gerenciar assinaturas. Por meio do navegador web, o cliente pode acessar informações sobre sua assinatura, realizar alterações e iniciar o processo de pagamento.
- **assinatura controller (backend)**: desenvolvido em JavaScript, este controlador gerencia as solicitações relacionadas às assinaturas. Ele recebe as credenciais do usuário autenticado, valida os dados necessários e redireciona o cliente para a tela de checkout do Stripe. Após o processamento do pagamento, o controlador atualiza o status da assinatura no sistema.
- **integração com stripe (sistema externo)**: este serviço gerencia o processamento dos pagamentos das assinaturas. Ele fornece uma tela de checkout segura e comunica, em tempo real, atualizações sobre o status do pagamento por meio de webhooks enviados ao sistema SmartFin.
- **integração com clerk (sistema externo)**: este serviço mantém as informações das assinaturas dos clientes sincronizadas e atualizadas em tempo real, garantindo que o status de acesso ao sistema esteja sempre alinhado com a situação de pagamento.

## 2.2.4. Modelagem Banco de Dados

<div align="center">

![Figura 11: Modelagem Banco de Dados](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/smartfin-db-transactions.png)

_Figura 11: Modelagem Banco de Dados_

</div>

Na **Figura 11**, o modelo de dados apresenta a estrutura para o gerenciamento de transações financeiras. A tabela principal Transactions (em verde) armazena informações detalhadas como tipo, categoria, valor, data e método de pagamento, além de referências a outras tabelas.

Os tipos de transações estão em Transaction Types (em azul), enquanto as categorias estão em Transaction Categories (em amarelo), e os métodos de pagamento em Transaction Payment Methods (em roxo).

As relações entre as tabelas conectam cada transação aos seus respectivos tipo, categoria e método de pagamento, criando uma base flexível e organizada para o controle financeiro.

</details>

---

<details open>
<summary><h1>2.3. Stack Tecnológica</h1></summary>

## 2.3.1. Linguagens de Programação

> **Javascript**: Uma linguagem versátil para desenvolvimento de software em uma variedade de contextos e aplicações. Possui flexibilidade e capacidade de criar interfaces de usuários interativas e dinâmicas.
>
> **Typescript**: Utilizado pelo NextJS<sup>[17]</sup> com compatibilidade ao Javascript. Oferece os benefícios da tipagem estática, permitindo a escrita de códigos mais legível e escalável.

## 2.3.2. Frameworks e Bibliotecas

> **Clerk<sup>[3]</sup>**: Conjunto completo de interfaces de usuário incorporáveis, APIs flexíveis e painéis de administração para autenticar e gerenciar seus usuários.
>
> **Gemini<sup>[8]</sup>**: Um chatbot desenvolvido pela Google.
>
> **NextJS<sup>[17]</sup>**: Permite a construção de sistemas eficientes e escaláveis.
>
> **PostgreSQL<sup>[20]</sup>**: Ideal para aplicações que requerem armazenamento de grandes volumes de dados.
>
> **Prisma<sup>[22]</sup>**: Um ORM (Object-Relational Mapping) que ajuda a criar aplicações mais rapidamente e cometer menos erros com um kit de ferramentas de banco de dados opensource, como PostgreSQL.
>
> **React Hook Form<sup>[23]</sup>**: Ajuda a gerenciar formulários complexos.
>
> **Shadcn<sup>[24]</sup>**: Componentes projetados que adicionar aos aplicativos.
>
> **Stripe<sup>[26]</sup>**: Oferece processamento de pagamentos online e presenciais, bem como soluções financeiras para empresas de todos os portes.
>
> **Tailwind CSS<sup>[27]</sup>**: Facilita o design responsivo e estilização rápida de componentes web.
>
> **Zod<sup>[31]</sup>**: Permite definir tipos de dados utilizando uma sintaxe concisa, garantindo que apenas dados válidos sejam aceitos.

## 2.3.3. Ferramentas de Desenvolvimento e Gestão de Projetos

> **Conventional Commits 1.0.0<sup>[4]</sup>**: Fornece um conjunto fácil de regras para criar um histórico de commit explícito.
>
> **Cypress<sup>[5]</sup>**: Uma ferramente de automação de teste E2E.
>
> **ESLint<sup>[6]</sup>**: O ESLint é um linter, uma ferramenta de análise estática, para as linguagens Javascript e Typescript.
>
> **git-commit-msg-linter<sup>[9]</sup>**: Utilizado em conjunto com o Conventional Commits para padronizar as mensagens enviadas durante os commits.
>
> **Github Actions<sup>[10]</sup>**: Facilita a execução de testes, a construção de artefatos, a implementação de aplicativos e a automação de tarefas repetitivas, garantindo que o código seja sempre testado e pronto para produção.
>
> **GitHub Project**: Com recursos como quadros Kanban, ele facilita a visualização do fluxo de trabalho e a colaboração entre os membros da equipe.
>
> **Git Hooks<sup>[11]</sup>**: Utilizado com o Husky e lint-staged, aplicado como gancho do lado do cliente ao realizar o commit.
>
> **Husky<sup>[12]</sup>**: Melhora os commits com o lint automático das mensagens de commit, código e testes ao fazer commit ou push.
>
> **Jest<sup>[13]</sup>**: Um framework de teste em JavaScript projetado para garantir a correção de qualquer código JavaScript.
>
> **Kanban**: Ajuda a equipe a visualizar tarefas, limitar o trabalho em progresso e melhorar continuamente os processos de desenvolvimento
>
> **lint-staged<sup>[14]</sup>**: Execute linters em arquivos git preparados para evitar de enviar erros para a base de código.
>
> **NeonDB<sup>[16]</sup>**: Uma plataforma sem servidor projetada para ajudar a criar aplicativos confiáveis ​​e escaláveis ​​com mais rapidez.
>
> **Prettier<sup>[21]</sup>**: Um formatador de código opinativo.
>
> **SonarCloud<sup>[25]</sup>**: Ajuda a manter a qualidade do código e a segurança, fornecendo feedback contínuo e recomendações para melhorias, essencial para manter a robustez do projeto.
>
> **TDD**: Assegura que o código atenda aos requisitos especificados e promove a criação de código mais limpo e menos propenso a erros, melhorando a qualidade e a manutenção do software
>
> **Vercel<sup>[29]</sup>**: A Vercel fornece ferramentas de desenvolvedor e infraestrutura de nuvem para criar, dimensionar e proteger uma web mais rápida e personalizada.
>
> **Visual Studio Code<sup>[30]</sup>**: Oferece recursos como autocompletar inteligente, depuração integrada, terminal embutido e uma vasta coleção de extensões.
>
> **Wiki do Github**: Útil para registrar informações importantes, guias de uso, decisões de design e outras documentações que ajudam a equipe a manter-se alinhada.

</details>

---

# 2.4. Considerações de Segurança

**Autenticação Segura**: Utilizar métodos de autenticação para garantir que o usuário tenha acesso seguro à sua conta. Isso inclui a verificação de sua identidade protegida por técnicas de autenticação. É utilizado a integração com a tecnologia Clerk<sup>[3]</sup> para garantir o método de autenticação segura.

**Pagamento Seguro**: Utilizar métodos de verificação para garantir que o usuário tenha acesso seguro a tela de checkout para efetuar o pagamento da sua assinatura. Isso inclui a verificação de sua identidade protegida por técnicas de autenticação. É utilizado a integração com a tecnologia Stripe<sup>[26]</sup> para garantir o método de pagamento seguro.
