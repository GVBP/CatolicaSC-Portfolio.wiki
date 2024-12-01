## Especificação Técnica

Essa aplicação abordará uma arquitetura geral monolítica, utilizando como tecnologia o NextJS<sup>[17]</sup>, que é um um framework React com foco em produção e eficiência criado e mantido pelos engenheiros da Vercel<sup>[29]</sup>. A representação de design segue o modelo C4, com as três principais camadas, contexto, contêiner e componentes sendo representadas nesse documento, na seção [Modelos C4](https://github.com/GVBP/CatolicaSC-Portfolio/wiki/EspecificacaoTecnica#modelos-c4).

---

## Requisitos de Software

A seção de Requisitos de Software mostra os elementos funcionais e não-funcionais que compõem o software. Estes requisitos são essenciais para garantir que a aplicação atenda às necessidades dos usuários. O diagrama de caso de uso é abordado na seção [Representação dos Requisitos](https://github.com/GVBP/CatolicaSC-Portfolio/wiki/EspecificacaoTecnica#representação-dos-requisitos).

### Lista de Requisitos

#### Requisitos Funcionais (RF):

<!-- Continuar: Implementar os RFs -->

**(RF1)**: .

#### Requisitos Não-Funcionais (RNF):

**Segurança (RNF1)**: O sistema deve garantir um acesso seguro ao usuário por meio da autenticação.

**Usabilidade (RNF2)**: O sistema deve ter uma interface de usuário intuitiva e amigável, facilitando a navegação e o uso por parte dos usuários.

**Desempenho (RNF3)**: O sistema deve ser capaz de manter um desempenho imediato nas respostas das operações.

**Manutenção (RNF4)**: O sistema deve ser fácil de manter e atualizar, com processos claros para implementar correções de bugs, adicionar recursos e garantir a compatibilidade com atualizações de sistemas operacionais e navegadores.

**Linguagens de Programação (RNF5)**: O sistema deve ser desenvolvido utilizando a tecnologia NextJS, incluindo a interface do usuário e a lógica de negócios no lado do cliente e servidor.

**Banco de Dados (RNF6)**: O sistema deve utilizar o PostgreSQL como banco de dados principal para armazenamento e gerenciamento de dados.

### Representação dos Requisitos

Nesta seção, é abordado a representação dos Requisitos Funcionais (RFs) por meio de um Diagrama de Casos de Uso (UML) para o aplicativo SmartFin. Este diagrama fornecerá uma visão geral das principais funcionalidades que o sistema oferecerá aos usuários, permitindo uma compreensão clara das interações entre o usuário e o sistema.

#### Diagrama de Caso de Uso:

O diagrama de caso de uso está dividido em 2UC's.

<!-- Continuar: Implementar os 2UC's -->

---

## Considerações de Design

Nesta seção, é explorado as considerações de design que guiarão o desenvolvimento do aplicativo SmartFin, além disso, terá aspectos relacionados à usabilidade, experiência do usuário, arquitetura de software e design visual. O banco será disponibilizado via cloud por meio da plataforma NeonDB<sup>[16]</sup>.

### Visão Inicial da Arquitetura

<!-- Continuar: Implementar a visão inicial da arquitetura -->

### Padrões de Arquitetura

Nesta seção, é apresentado os padrões de arquitetura selecionados para orientar o desenvolvimento do aplicativo SmartFin.

- RESTful APIs;
- Single Page Application (SPA);
- Aplicação Monolítica.

### Modelos C4

Os modelos C4<sup>[2]</sup> (Context, Containers, Components, Code) oferecem uma estrutura robusta para detalhar a arquitetura de um sistema em diferentes níveis de abstração.

#### Contexto (Context) - Nível 1:

<!-- Continuar: Implementar o Contexto (Context) - Nível 1 -->

#### Contêineres (Containers) - Nível 2:

<!-- Continuar: Implementar o Contêineres (Containers) - Nível 2 -->

#### Componentes (Components) - Nível 3:

<!-- Continuar: Implementar o Componentes (Components) - Nível 3 -->

---

## Stack Tecnológica

### Linguagens de Programação

**Javascript**: Uma linguagem versátil para desenvolvimento de software em uma variedade de contextos e aplicações. Possui flexibilidade e capacidade de criar interfaces de usuários interativas e dinâmicas.

**Typescript**: Utilizado pelo NextJS<sup>[17]</sup> com compatibilidade ao Javascript. Oferece os benefícios da tipagem estática, permitindo a escrita de códigos mais legível e escalável.

### Frameworks e Bibliotecas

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

### Ferramentas de Desenvolvimento e Gestão de Projetos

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

---

## Considerações de Segurança

**Autenticação Segura**: Utilizar métodos de autenticação para garantir que o usuário tenha acesso seguro à sua conta. Isso inclui a verificação de sua identidade protegida por técnicas de autenticação. É utilizado a integração com a tecnologia Clerk<sup>[3]</sup> para garantir o método de autenticação segura.

**Pagamento Seguro**: Utilizar métodos de verificação para garantir que o usuário tenha acesso seguro a tela de checkout para efetuar o pagamento da sua assinatura. Isso inclui a verificação de sua identidade protegida por técnicas de autenticação. É utilizado a integração com a tecnologia Stripe<sup>[26]</sup> para garantir o método de pagamento seguro.
