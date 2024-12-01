# 2. Especificação Técnica

Essa aplicação abordará uma arquitetura geral monolítica, utilizando como tecnologia o NextJS<sup>[17]</sup>, que é um um framework React com foco em produção e eficiência criado e mantido pelos engenheiros da Vercel<sup>[29]</sup>. A representação de design segue o modelo C4, com as três principais camadas, contexto, contêiner e componentes sendo representadas nesse documento, na seção [2.2.3. Modelos C4](https://github.com/GVBP/CatolicaSC-Portfolio/wiki/EspecificacaoTecnica#223-modelos-c4).

---

<details>
<summary><h1>2.1. Requisitos de Software</h1></summary>

A seção de Requisitos de Software mostra os elementos funcionais e não-funcionais que compõem o software. Estes requisitos são essenciais para garantir que a aplicação atenda às necessidades dos usuários. O diagrama de caso de uso é abordado na seção [2.1.2. Representação dos Requisitos](https://github.com/GVBP/CatolicaSC-Portfolio/wiki/EspecificacaoTecnica#212-representação-dos-requisitos).

## 2.1.1. Lista de Requisitos

### Requisitos Funcionais (RF):

<!-- Continuar: Implementar os RFs -->

**(RF1)**: .

### Requisitos Não-Funcionais (RNF):

**Segurança (RNF1)**: O sistema deve garantir um acesso seguro ao usuário por meio da autenticação.

**Usabilidade (RNF2)**: O sistema deve ter uma interface de usuário intuitiva e amigável, facilitando a navegação e o uso por parte dos usuários.

**Desempenho (RNF3)**: O sistema deve ser capaz de manter um desempenho imediato nas respostas das operações.

**Manutenção (RNF4)**: O sistema deve ser fácil de manter e atualizar, com processos claros para implementar correções de bugs, adicionar recursos e garantir a compatibilidade com atualizações de sistemas operacionais e navegadores.

**Linguagens de Programação (RNF5)**: O sistema deve ser desenvolvido utilizando a tecnologia NextJS, incluindo a interface do usuário e a lógica de negócios no lado do cliente e servidor.

**Banco de Dados (RNF6)**: O sistema deve utilizar o PostgreSQL como banco de dados principal para armazenamento e gerenciamento de dados.

## 2.1.2. Representação dos Requisitos

Nesta seção, é abordado a representação dos Requisitos Funcionais (RFs) por meio de um Diagrama de Casos de Uso (UML) para o aplicativo SmartFin. Este diagrama fornecerá uma visão geral das principais funcionalidades que o sistema oferecerá aos usuários, permitindo uma compreensão clara das interações entre o usuário e o sistema.

### Diagrama de Caso de Uso:

O diagrama de caso de uso está dividido em 2UC's.

<!-- Continuar: Implementar os 2UC's -->

</details>

---

<details>
<summary><h1>2.2. Considerações de Design</h1></summary>

Nesta seção, é explorado as considerações de design que guiarão o desenvolvimento do aplicativo SmartFin, além disso, terá aspectos relacionados à usabilidade, experiência do usuário, arquitetura de software e design visual. O banco será disponibilizado via cloud por meio da plataforma NeonDB<sup>[16]</sup>.

## 2.2.1. Visão Inicial da Arquitetura

<div align="center">

![Figura 4: Visão Arquitetura Simples](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/visao_arquitetura_simples.png)

_Figura 4: Visão Arquitetura Simples_

</div>

**Figura 4** ilustra uma visão simplificada da arquitetura inicial do sistema. Primeiramente, o cliente, por meio de um navegador, faz uma requisição para a aplicação com a expectativa de acessar as funcionalidades do sistema SmartFin. A aplicação, sendo monolítica, processa a requisição e busca atender às expectativas do usuário dentro do escopo de suas funcionalidades. A aplicação possuí componentes que trabalham em conjunto para processar as requisições do usuário. Esses componentes, representados na Figura 4, são divididos em três camadas:

- **camada de interface gráfica**: responsável pela interface visual e por algumas regras de negócio executadas no navegador, utilizando HTML e JavaScript;
- **camada de serviço**: tem por objetivo conectar a aplicação a serviços internos e externos, incluindo a comunicação com a terceira camada;
- **camada de acesso aos dados**: representa o banco de dados, no qual as informações são armazenadas e recuperadas conforme necessário.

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

**Figura 5** ilustra o diagrama de contexto do sistema SmartFin, destacando os principais atores externos e suas interações com o sistema, são eles:

- **cliente (pessoa)**: utiliza um navegador web para interagir com o sistema SmartFin e deve possuir uma conta de acesso;
- **controle financeiro pessoal (aplicação)**: no centro do diagrama, a aplicação SmartFin é responsável por processar as requisições recebidas. Permite ao usuário, registrar lançamentos e visualizar o relatório financeiro;
- **integração com clerk (sistema)**: o serviço de integração é responsável por obter informações sobre autenticação e gerenciamento de conta.
- **integração com stripe (sistema)**: o serviço de integração é responsável por obter informações sobre o pagamento e gerenciamento de assinaturas.
- **integração com gemini (sistema)**: o serviço de integração é responsável por obter insights personalizados.

### Contêineres (Containers) - Nível 2:

<div align="center">

![Figura 6: Modelo C4 (Containers)](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ConteinerWeb.png)

_Figura 6: Modelo C4 (Containers)_

</div>

**Figura 6** ilustra o diagrama de contêineres do sistema financeiro pessoal SmartFin, destacando a arquitetura interna e as interações entre os principais contêineres, que são:

- **cliente (pessoa)**: o usuário que interage com o sistema através do aplicativo de página única. Este cliente possui uma conta de acesso que permite registrar despesas e visualizar relatórios financeiros;
- **aplicativo de página única**: este é o frontend do sistema, que oferece a interface gráfica para o cliente. Através do navegador web, o cliente faz requisições que são enviadas para a aplicação. Este componente também recebe dados do banco de dados para apresentar ao usuário;
- **aplicação**: este componente é desenvolvido com a tecnologia nextjs. Ele processa as requisições do aplicativo de página única, executa a lógica de negócios necessária e coordena as operações com os outros componentes, como o banco de dados e a comunicação com os demais serviços;
- **base de dados**: utilizando o postgresql, este componente armazena os dados do sistema, incluindo dados dos usuários e seus lançamentos. Ele responde às requisições da aplicação para ler e gravar dados conforme necessário;
- **integração com clerk (sistema)**: o serviço de integração é responsável por obter informações sobre autenticação e gerenciamento de conta.
- **integração com stripe (sistema)**: o serviço de integração é responsável por obter informações sobre o pagamento e gerenciamento de assinaturas.
- **integração com gemini (sistema)**: o serviço de integração é responsável por obter insights personalizados.

### Componentes (Components) - Nível 3:

<!-- Continuar: Implementar o Componentes (Components) - Nível 3 -->

O diagrama de componentes ilustra como um contêiner é formado por diferentes componentes, indicando suas responsabilidades individuais e detalhes específicos de tecnologia ou implementação. As figuras 7, 8, 9 e 10 a seguir são representações detalhadas, divididas em partes, do contêiner Aplicação.

<div align="center">

![Figura 7: Modelo C4 (Components) - Parte 1 - Login](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ComponenteLogin.png)

_Figura 7: Modelo C4 (Components) - Parte 1 - Login_

</div>

**Figura 7** ilustra a funcionalidade de Login, detalhando a interação entre os componentes envolvidos na autenticação dos usuários, sendo:

- **aplicativo de página única**: este é o frontend do sistema, que oferece a interface gráfica para o cliente. Através do navegador web, o cliente faz requisições que são enviadas para a aplicação. Este componente também recebe dados do banco de dados para apresentar ao usuário;
- **sign in (controller)**: implementado em javascript, este controlador recebe as credenciais de login do aplicativo de página única, valida-as e permite que o usuário acesse o sistema se as credenciais forem corretas.
- **integração com clerk (sistema)**: o serviço de integração é responsável por obter informações sobre autenticação e gerenciamento de conta.

<div align="center">

![Figura 8: Modelo C4 (Components) - Parte 2 - Dashboard](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ComponenteDashboard.png)

_Figura 8: Modelo C4 (Components) - Parte 2 - Dashboard_

</div>

**Figura 8** ilustra a funcionalidade da Dashboard, detalhando a visualização gráfica de relatórios. Os componentes são:

- **aplicativo de página única**: este é o frontend do sistema, que oferece a interface gráfica para o cliente. Através do navegador web, o cliente faz requisições que são enviadas para a aplicação. Este componente também recebe dados do banco de dados para apresentar ao usuário;
- **dashboard (controller)**: implementado em javascript, este controlador gerencia as solicitações dos usuários para visualizar relatórios gráficos, além de solicitar uma análise das transações realizadas no mês informado. Ele recebe as requisições do aplicativo de página única, valida-as e encaminha-as para a base de dados ou solicita a geração de uma análise do mês selecionado para o modelo de ia;
- **base de dados**: utilizando postgresql, esta base de dados armazena informações de receitas, despesas e investimentos dos usuários e outros dados financeiros necessários para a geração de relatórios gráficos. Os serviços de transações leem e escrevem dados na base de dados.
- **integração com gemini (sistema)**: o serviço de integração é responsável por retornar insights personalizados com base na análise dos registros mensal lançados pelo cliente.

<div align="center">

![Figura 9: Modelo C4 (Components) - Parte 3 - Transações](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ComponenteTransacoes.png)

_Figura 9: Modelo C4 (Components) - Parte 3 - Transações_

</div>

**Figura 9** ilustra a funcionalidade da Transação, detalhando a visualização do lançamento de receitas, despesas ou investimentos. Os componentes são:

- **aplicativo de página única**: este é o frontend do sistema, que oferece a interface gráfica para o cliente. Através do navegador web, o cliente faz requisições que são enviadas para a aplicação. Este componente também recebe dados do banco de dados para apresentar ao usuário;
- **transações (controller)**: implementado em javascript, este controlador gerencia as solicitações dos usuários para registrar os tipos de despesa, receita ou investimento. Ele recebe as requisições do aplicativo de página única, valida-as e encaminha-as para a base de dados;
- **base de dados**: utilizando postgresql, esta base de dados armazena informações de receitas, despesas e investimentos dos usuários. Os serviços de transações leem e escrevem dados na base de dados.

<div align="center">

![Figura 10: Modelo C4 (Components) - Parte 4 - Assinaturas](https://github.com/GVBP/CatolicaSC-Portfolio/blob/main/docs/C4ComponenteAssinatura.png)

_Figura 10: Modelo C4 (Components) - Parte 4 - Assinaturas_

</div>

**Figura 10** ilustra a funcionalidade da Assinatura, detalhando a interação entre os componentes envolvidos na assinatura dos usuários, sendo:

- **aplicativo de página única**: este é o frontend do sistema, que oferece a interface gráfica para o cliente. Através do navegador web, o cliente faz requisições que são enviadas para a aplicação. Este componente também recebe dados do banco de dados para apresentar ao usuário;
- **assinatura (controller)**: implementado em javascript, este controlador recebe a credencial do usuário autenticado, valida-as informações necessárias e redireciona para a tela de chekout do stripe.
- **integração com stripe (sistema)**: o serviço de integração é responsável por gerenciar o pagamento das assinaturas, retornando em tempo real as atualizações sobre o status de pagamento das assinaturas do cliente para a aplicação smartfin, por meio de um webhook.
- **integração com clerk (sistema)**: o serviço de integração é responsável por manter as informações das assinaturas dos clientes atualizadas em tempo real.

</details>

---

<details>
<summary><h1>2.3. Stack Tecnológica</h1></summary>

## 2.3.1. Linguagens de Programação

**Javascript**: Uma linguagem versátil para desenvolvimento de software em uma variedade de contextos e aplicações. Possui flexibilidade e capacidade de criar interfaces de usuários interativas e dinâmicas.

**Typescript**: Utilizado pelo NextJS<sup>[17]</sup> com compatibilidade ao Javascript. Oferece os benefícios da tipagem estática, permitindo a escrita de códigos mais legível e escalável.

## 2.3.2. Frameworks e Bibliotecas

**Clerk<sup>[3]</sup>**: Conjunto completo de interfaces de usuário incorporáveis, APIs flexíveis e painéis de administração para autenticar e gerenciar seus usuários.

**Gemini<sup>[8]</sup>**: Um chatbot desenvolvido pela Google.

**NextJS<sup>[17]</sup>**: Permite a construção de sistemas eficientes e escaláveis.

**PostgreSQL<sup>[20]</sup>**: Ideal para aplicações que requerem armazenamento de grandes volumes de dados.

**Prisma<sup>[22]</sup>**: Um ORM (Object-Relational Mapping) que ajuda a criar aplicações mais rapidamente e cometer menos erros com um kit de ferramentas de banco de dados opensource, como PostgreSQL.

**React Hook Form<sup>[23]</sup>**: Ajuda a gerenciar formulários complexos.

**Shadcn<sup>[24]</sup>**: Componentes projetados que adicionar aos aplicativos.

**Stripe<sup>[26]</sup>**: Oferece processamento de pagamentos online e presenciais, bem como soluções financeiras para empresas de todos os portes.

**Tailwind CSS<sup>[27]</sup>**: Facilita o design responsivo e estilização rápida de componentes web.

**Zod<sup>[31]</sup>**: Permite definir tipos de dados utilizando uma sintaxe concisa, garantindo que apenas dados válidos sejam aceitos.

## 2.3.3. Ferramentas de Desenvolvimento e Gestão de Projetos

**Conventional Commits 1.0.0<sup>[4]</sup>**: Fornece um conjunto fácil de regras para criar um histórico de commit explícito.

**Cypress<sup>[5]</sup>**: Uma ferramente de automação de teste E2E.

**ESLint<sup>[6]</sup>**: O ESLint é um linter, uma ferramenta de análise estática, para as linguagens Javascript e Typescript.

**git-commit-msg-linter<sup>[9]</sup>**: Utilizado em conjunto com o Conventional Commits para padronizar as mensagens enviadas durante os commits.

**Github Actions<sup>[10]</sup>**: Facilita a execução de testes, a construção de artefatos, a implementação de aplicativos e a automação de tarefas repetitivas, garantindo que o código seja sempre testado e pronto para produção.

**GitHub Project**: Com recursos como quadros Kanban, ele facilita a visualização do fluxo de trabalho e a colaboração entre os membros da equipe.

**Git Hooks<sup>[11]</sup>**: Utilizado com o Husky e lint-staged, aplicado como gancho do lado do cliente ao realizar o commit.

**Husky<sup>[12]</sup>**: Melhora os commits com o lint automático das mensagens de commit, código e testes ao fazer commit ou push.

**Jest<sup>[13]</sup>**: Um framework de teste em JavaScript projetado para garantir a correção de qualquer código JavaScript.

**Kanban**: Ajuda a equipe a visualizar tarefas, limitar o trabalho em progresso e melhorar continuamente os processos de desenvolvimento

**lint-staged<sup>[14]</sup>**: Execute linters em arquivos git preparados para evitar de enviar erros para a base de código.

**NeonDB<sup>[16]</sup>**: Uma plataforma sem servidor projetada para ajudar a criar aplicativos confiáveis ​​e escaláveis ​​com mais rapidez.

**Prettier<sup>[21]</sup>**: Um formatador de código opinativo.

**SonarCloud<sup>[25]</sup>**: Ajuda a manter a qualidade do código e a segurança, fornecendo feedback contínuo e recomendações para melhorias, essencial para manter a robustez do projeto.

**TDD**: Assegura que o código atenda aos requisitos especificados e promove a criação de código mais limpo e menos propenso a erros, melhorando a qualidade e a manutenção do software

**Vercel<sup>[29]</sup>**: A Vercel fornece ferramentas de desenvolvedor e infraestrutura de nuvem para criar, dimensionar e proteger uma web mais rápida e personalizada.

**Visual Studio Code<sup>[30]</sup>**: Oferece recursos como autocompletar inteligente, depuração integrada, terminal embutido e uma vasta coleção de extensões.

**Wiki do Github**: Útil para registrar informações importantes, guias de uso, decisões de design e outras documentações que ajudam a equipe a manter-se alinhada.

</details>

---

# 2.4. Considerações de Segurança

**Autenticação Segura**: Utilizar métodos de autenticação para garantir que o usuário tenha acesso seguro à sua conta. Isso inclui a verificação de sua identidade protegida por técnicas de autenticação. É utilizado a integração com a tecnologia Clerk<sup>[3]</sup> para garantir o método de autenticação segura.

**Pagamento Seguro**: Utilizar métodos de verificação para garantir que o usuário tenha acesso seguro a tela de checkout para efetuar o pagamento da sua assinatura. Isso inclui a verificação de sua identidade protegida por técnicas de autenticação. É utilizado a integração com a tecnologia Stripe<sup>[26]</sup> para garantir o método de pagamento seguro.
