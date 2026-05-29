# 🧪 Relatório de Testes de Software Completo — BinaryLibrary

Este relatório documenta a especificação, execução e validação da suíte de testes de software para o sistema **BinaryLibrary**, correlacionando as rotas da aplicação, regras de negócio e os algoritmos de ordenação e busca às suas respectivas *Issues*.

---

## CT-001: Autenticação de Usuário com Sucesso
*Mapeado diretamente à **Issue #1: Implementação do Sistema de Autenticação e Login***

### Informações Gerais
* **Código do Teste:** CT-001
* **Nome do Teste:** Validar Login com Usuário Correto
* **Responsável:** Danilo Alves
* **Data do Teste:** 25/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Tela de Login (`UserController::login`)
* **Tipo de Teste:** Funcional
* **Prioridade:** Crítica

### Descrição do Cenário
* **Objetivo do Teste:** Validar se um utilizador previamente cadastrado consegue autenticar-se e inicializar a sessão corretamente.
* **Explicação da Tela:** Formulário em HTML integrado à Navbar que recebe e-mail e password via método POST.
* **Pré-condições:** O utilizador deve estar registado na tabela `tb_users`.
* **Dados de Entrada:** `$_POST['user'] = "johndoe@email.com"`, `$_POST['pass'] = "123456"`
* **Passos para Execução:**
  1. Aceder à rota `?action=login`.
  2. Preencher os campos de e-mail e password com dados válidos.
  3. Clicar no botão "Entrar".
* **Resultado Esperado:** Redirecionamento seguro para a Home (`action=cards`) e a variável `$_SESSION['user']` preenchida.
* **Resultado Obtido:** Redirecionamento executado com sucesso e sessão ativa.
* **Status:** 🟢 Aprovado
* **Observações:** Sessão guardada de forma segura na superglobal do PHP.

---

## CT-002: Autenticação de Usuário com Credenciais Inválidas
*Mapeado diretamente à **Issue #1: Implementação do Sistema de Autenticação e Login***

### Informações Gerais
* **Código do Teste:** CT-002
* **Nome do Teste:** Bloqueio de Autenticação com Senha Incorreta
* **Responsável:** David Vicentini
* **Data do Teste:** 26/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Tela de Login (`UserController::login`)
* **Tipo de Teste:** Segurança / Funcional
* **Prioridade:** Crítica

### Descrição do Cenário
* **Objetivo do Teste:** Garantir que o sistema barra acessos com palavras-passe incorretas e exibe feedback visual de erro.
* **Explicação da Tela:** Formulário de autenticação.
* **Pré-condições:** Nenhuma.
* **Dados de Entrada:** `$_POST['user'] = "johndoe@email.com"`, `$_POST['pass'] = "senha_errada"`
* **Passos para Execução:**
  1. Preencher o formulário de login com uma password inválida.
  2. Submeter o formulário.
* **Resultado Esperado:** Permanecer na página de login, mantendo a sessão protegida e exibindo o alerta "Usuário ou senha incorretos".
* **Resultado Obtido:** O sistema bloqueou o acesso e injetou o alerta Bootstrap corretamente na View.
* **Status:** 🟢 Aprovado
* **Observações:** Nenhuma.

---

## CT-003: Validação de Regra de Negócio de Tamanho da Descrição do Livro
*Mapeado diretamente à **Issue #2: Modelo de Domínio e Entidades do Livro***

### Informações Gerais
* **Código do Teste:** CT-003
* **Nome do Teste:** Impedir Descrição de Livro Inferior a 10 Caracteres
* **Responsável:** Leandro Santos
* **Data do Teste:** 27/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Modelo da Entidade (`App\Models\Book`)
* **Tipo de Teste:** Funcional / Regra de Negócio
* **Prioridade:** Média

### Descrição do Cenário
* **Objetivo do Teste:** Garantir que a aplicação impede a atribuição de descrições vazias ou muito curtas (menos de 10 caracteres) na criação do objeto.
* **Explicação da Tela:** Camada de lógica estrutural em backend (`setDescription`).
* **Pré-condições:** Nenhuma.
* **Dados de Entrada:** `$description = "Curto"` (5 caracteres)
* **Passos para Execução:**
  1. Instanciar a classe `Book`.
  2. Chamar o método `$book->setDescription("Curto")`.
* **Resultado Esperado:** O método deve ignorar a atribuição, mantendo o atributo não inicializado ou nulo, bloqueando dados inconsistentes.
* **Resultado Obtido:** A validação barrou a string com sucesso, mantendo a consistência do objeto.
* **Status:** 🟢 Aprovado
* **Observações:** Testado localmente e validado de forma automatizada via PHPUnit.

---

## CT-004: Ordenação Alfabética de Livros (Algoritmo Quicksort)
*Mapeado diretamente à **Issue #4: Algoritmo Quicksort para Ordenação de Dados***

### Informações Gerais
* **Código do Teste:** CT-004
* **Nome do Teste:** Validar Ordenação Estática por Strings (Slugs)
* **Responsável:** Danilo Alves
* **Data do Teste:** 27/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Utilitário Algorítmico (`App\Utils\Quicksort`)
* **Tipo de Teste:** Performance / Funcional
* **Prioridade:** Alta

### Descrição do Cenário
* **Objetivo do Teste:** Validar se o método `stringSort` organiza um vetor desalinhado de slugs em ordem alfabética crescente perfeita.
* **Explicação da Tela:** Componente lógico de ordenação em baixo nível utilizado na indexação e preparação para a busca.
* **Pré-condições:** O array não deve estar vazio.
* **Dados de Entrada:** `["eu-robo", "clean-code", "o-alquimista"]`
* **Passos para Execução:**
  1. Passar o array para o método `Quicksort::stringSort($arr, 0, count($arr)-1)`.
  2. Avaliar as posições de indexação resultantes.
* **Resultado Esperado:** O array deve mudar de forma estável para: `["clean-code", "eu-robo", "o-alquimista"]`.
* **Resultado Obtido:** Array ordenado perfeitamente em ordem alfabética através de divisões por pivô.
* **Status:** 🟢 Aprovado
* **Observações:** Essencial para garantir o pré-requisito da Busca Binária.

---

## CT-005: Pesquisa de Alta Performance (Algoritmo Busca Binária)
*Mapeado diretamente à **Issue #5: Sistema de Busca Global Otimizada***

### Informações Gerais
* **Código do Teste:** CT-005
* **Nome do Teste:** Localização Otimizada de Slug Existente via Busca Binária
* **Responsável:** David Vicentini
* **Data do Teste:** 28/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Barra de Busca Principal (`BookController::search`)
* **Tipo de Teste:** Funcional / Algorítmico
* **Prioridade:** Crítica

### Descrição do Cenário
* **Objetivo do Teste:** Validar a eficácia da busca binária em encontrar a posição exata de um livro num tempo logarítmico.
* **Explicação da Tela:** Campo de pesquisa na Navbar do layout estruturado.
* **Pré-condições:** A lista de entrada submetida ao algoritmo deve ter sido previamente processada pelo Quicksort.
* **Dados de Entrada:** Array ordenado: `["clean-code", "eu-robo"]`, Alvo (`$target`): `"clean-code"`
* **Passos para Execução:**
  1. Submeter o termo `"clean-code"` no input de pesquisa.
  2. Invocar o método `BinarySearch::byString()`.
* **Resultado Esperado:** O algoritmo deve retornar o índice `0` (localização exata da string).
* **Resultado Obtido:** Retornou com precisão o índice correspondente, isolando o livro na tela.
* **Status:** 🟢 Aprovado
* **Observações:** Busca realizada em complexidade O(log n).

---

## CT-006: Tratamento de Registro Não Encontrado na Busca Binária
*Mapeado diretamente à **Issue #5: Sistema de Busca Global Otimizada***

### Informações Gerais
* **Código do Teste:** CT-006
* **Nome do Teste:** Validar Resposta para Termo Inexistente no Acervo
* **Responsável:** Leandro Santos
* **Data do Teste:** 29/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Barra de Busca Principal (`BookController::search`)
* **Tipo de Teste:** Tratamento de Erros / Exceções
* **Prioridade:** Média

### Descrição do Cenário
* **Objetivo do Teste:** Garantir que o sistema não gera avisos de índice indefinido ou falhas críticas quando uma pesquisa falha.
* **Explicação da Tela:** Exibição da mensagem de feedback na View de Cards.
* **Pré-condições:** O livro buscado não deve constar no banco de dados.
* **Dados de Entrada:** Termo pesquisado: `"livro-que-nao-existe"`
* **Passos para Execução:**
  1. Digitar o termo no campo de buscas e submeter.
* **Resultado Esperado:** O algoritmo deve retornar a flag `-1`, o controlador intercetará a falha e a View exibirá de forma amigável: "Nenhum livro foi encontrado".
* **Resultado Obtido:** O sistema mapeou o retorno `-1` com segurança e exibiu a mensagem de aviso na View.
* **Status:** 🟢 Aprovado
* **Observações:** Nenhuma.

---

## CT-007: Persistência Automatizada de Geração de Slugs
*Mapeado diretamente à **Issue #6: Tela de Cadastro de Novos Livros***

### Informações Gerais
* **Código do Teste:** CT-007
* **Nome do Teste:** Validar Sanitização Automática do Nome do Livro para URL Amigável
* **Responsável:** Danilo Alves
* **Data do Teste:** 29/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Auditoria de Dados (`BookController::create`)
* **Tipo de Teste:** Funcional / Integração
* **Prioridade:** Alta

### Descrição do Cenário
* **Objetivo do Teste:** Garantir que títulos com letras maiúsculas e espaços são transformados perfeitamente em slugs minúsculos separados por hifens.
* **Explicação da Tela:** Formulário de criação de livros (`views/books/create.php`).
* **Pré-condições:** Utilizador autenticado como administrador.
* **Dados de Entrada:** Nome do Livro inserido: `"Estruturas de Dados Avançadas"`
* **Passos para Execução:**
  1. Preencher os campos do formulário de criação de livros e clicar em "Salvar".
* **Resultado Esperado:** O sistema deve processar a string no backend e salvar no banco de dados o campo slug como: `"estruturas-de-dados-avançadas"`.
* **Resultado Obtido:** String limpa e convertida corretamente antes da gravação no banco SQLite.
* **Status:** 🟢 Aprovado
* **Observações:** Correção aplicada no método para evitar incompatibilidades de maiúsculas na busca binária.

---

## INT-001: Integração de Transações no Banco de Dados (Livros/Autores/Gêneros)
*Mapeado diretamente à **Issue #7: Camada de Persistência Relacional com SQLite***

### Informações Gerais
* **Código do Teste:** INT-001
* **Nome do Teste:** Validar Vínculos Pivot no Banco Relacional
* **Responsável:** David Vicentini
* **Data do Teste:** 29/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Repositório (`BookRepository::createBook`)
* **Tipo de Teste:** Integração
* **Prioridade:** Crítica

### Descrição do Cenário
* **Objetivo do Teste:** Garantir que ao salvar um livro, as chaves estrangeiras são populadas perfeitamente nas tabelas de relacionamento Many-to-Many (`tb_books_authors` e `tb_books_genres`).
* **Explicação da Tela:** Gravação em tabelas cruzadas no banco de dados.
* **Pré-condições:** Autores e gêneros passados por parâmetro já devem existir no banco.
* **Dados de Entrada:** Objeto `Book`, IDs de Autores: `[1]`, IDs de Gêneros: `[3]`
* **Passos para Execução:**
  1. Invocar a submissão de cadastro de um livro novo com vínculos.
  2. Efetuar um SELECT nas tabelas pivot usando o ID gerado.
* **Resultado Esperado:** Todas as tabelas adjacentes devem conter as referências indexadas sem falhas de integridade referencial.
* **Resultado Obtido:** Gravação efetuada com sucesso em todas as tabelas Pivot de forma síncrona.
* **Status:** 🟢 Aprovado
* **Observações:** Operação envelopada sob bloco PDO Transaction.

---

## UI-001: Renderização Dinâmica e Condicional da Navbar no Layout Global
*Mapeado diretamente à **Issue #8: Componentização de Telas e Master Layout***

### Informações Gerais
* **Código do Teste:** UI-001
* **Nome do Teste:** Validar Condicional Visual de Sessão Ativa
* **Responsável:** Leandro Santos
* **Data do Teste:** 29/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Barra de Navegação Comum (`views/layout.php`)
* **Tipo de Teste:** Interface (UI)
* **Prioridade:** Alta

### Descrição do Cenário
* **Objetivo do Teste:** Garantir que o link do menu muda dinamicamente entre "Login" e "Perfil" baseado no estado logado da aplicação.
* **Explicação da Tela:** Componente `<nav>` renderizado no topo de todas as páginas da aplicação.
* **Pré-condições:** Alternar os estados do array global de sessões.
* **Dados de Entrada:** Estado A: `$_SESSION['user'] = null` | Estado B: `$_SESSION['user'] = ["name" => "Danilo"]`
* **Passos para Execução:**
  1. Abrir a aplicação deslogado e inspecionar o menu.
  2. Efetuar login com sucesso e avaliar novamente o mesmo item de menu.
* **Resultado Esperado:** No Estado A deve exibir "Login" com link para `action=login`. No Estado B deve exibir "Perfil" com link para `action=logout`.
* **Resultado Obtido:** Modificação em tempo de execução realizada dinamicamente com base na flag `$signedIn`.
* **Status:** 🟢 Aprovado
* **Observações:** Componentes visuais Bootstrap alinharam-se estavelmente em ambos os estados.

---

## INT-002: Automação Total e Pipeline de Integração Contínua (CI)
*Mapeado diretamente à **Issue #9: Configuração de Pipeline CI via GitHub Actions***

### Informações Gerais
* **Código do Teste:** INT-002
* **Nome do Teste:** Execução de Suíte PHPUnit via GitHub Actions
* **Responsável:** Danilo Alves
* **Data do Teste:** 29/05/2026
* **Versão do Sistema:** v1.1.0
* **Módulo/Tela:** Repositório Remoto (GitHub Workflow Engine)
* **Tipo de Teste:** Automação / Integração Contínua
* **Prioridade:** Alta

### Descrição do Cenário
* **Objetivo do Teste:** Garantir que modificações enviadas ao repositório ativam o robô do GitHub, isolam o ambiente e executam os testes com sucesso sem intervenção humana.
* **Explicação da Tela:** Painel da aba "Actions" no repositório do projeto.
* **Pré-condições:** Arquivo `.github/workflows/tests.yml` configurado na branch principal.
* **Dados de Entrada:** Execução do gatilho `git push origin main`.
* **Passos para Execução:**
  1. Enviar um commit local para o GitHub.
  2. Acompanhar a execução dos passos automatizados na nuvem.
* **Resultado Esperado:** O pipeline deve instalar as dependências do Composer, reconstruir o autoloader via classmap e rodar o `./vendor/bin/phpunit` retornando sucesso (check verde).
* **Resultado Obtido:** Pipeline compilou e validou todos os testes em tempo hábil, mantendo a integridade do código remota.
* **Status:** 🟢 Aprovado
* **Observações:** Ótima métrica de qualidade atingida para a submissão final.