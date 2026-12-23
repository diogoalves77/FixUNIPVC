# G16 - FixUNIPVC

Sistemas de Informação em Rede, 2026/2027. Avaliação dos protótipos do Projeto Final.

## Representante do grupo

**Diogo Alves** é responsável por efetuar a única submissão do grupo no Workshop do Moodle, indicando o grupo e título do projeto, todos os elementos, a ligação para este repositório e o endereço de publicação do protótipo. Os restantes elementos não devem duplicar a submissão.

## Elementos do grupo

| Aluno | GitHub |
| --- | --- |
| Diogo Alves | [@diogoalves77](https://github.com/diogoalves77) |
| Gonçalo Peres Costa | [@SurViVorG](https://github.com/SurViVorG) |

Docente: [Pedro Moreira](https://github.com/pedromoreira-estg).

## Protótipo

FixUNIPVC é uma app para a comunidade da UNIPVC reportar problemas nas escolas (Wi-Fi, casas de banho, aquecimento, equipamento, etc.), votar nos que já existem e acompanhar o estado até serem resolvidos. Os serviços técnicos usam a mesma app para atualizar o estado e responder.

- **Ligação para testar:** https://diogoalves77.github.io/FixUNIPVC/FixUNIPVC-prototipo.html
- **Repositório do código:** https://github.com/diogoalves77/FixUNIPVC

### Instruções de utilização

Abrir a ligação no computador ou no telemóvel. No ecrã de entrada já está preenchida uma conta de demonstração (`ana.costa@ipvc.pt`). Basta carregar em **Entrar**. Aceita qualquer email terminado em `@ipvc.pt`.

Sugerimos fazer estas tarefas pela ordem:

1. Entrar na app.
2. Na ESTG, encontrar um problema em aberto na biblioteca e votar nele.
3. A máquina de café do bar ficou com o teu dinheiro. Reportar o problema.
4. No **Perfil**, mudar para **Serviços técnicos** e passar o problema do aquecimento no auditório para "Em resolução", com uma nota.
5. Voltar a **Estudante** e ver que alertas recebeste.

Para começar de novo com os dados iniciais, usar **Perfil > Opções do protótipo > Recomeçar**, ou recarregar a página.

### Funcionalidades disponíveis

- Entrada só com email `@ipvc.pt`.
- Feed por escola, com filtros por categoria e estado e ordenação por votos ou data.
- Votar e seguir problemas.
- Reportar um problema com categoria, local, sala, descrição e fotografia.
- Aviso de possível duplicado enquanto se escreve o título, com a opção de votar no problema que já existe.
- Detalhe de cada problema com o histórico de estados (Reportado, Visto, Em resolução, Resolvido) e comentários.
- Alertas quando um problema que reportaste, votaste ou segues muda de estado.
- Perfil de serviços técnicos: mudar o estado com uma nota pública, responder em comentários e consultar um painel com contagens por estado, categorias e fila por número de votos.
- Eventos em tempo real simulados: ligar em **Perfil > Opções do protótipo**.

### Limitações conhecidas

- Não há servidor nem base de dados. Os dados são exemplos e as alterações perdem-se ao recarregar a página.
- A palavra-passe não é verificada.
- Os eventos em tempo real são uma sequência fixa, só para mostrar como a app reagiria. Na versão final chegariam do servidor.
- A troca entre Estudante e Serviços técnicos existe só para o protótipo. Na app real dependeria da conta.
- As fotografias ficam só no browser e não são enviadas para lado nenhum.

Este repositório reúne a apresentação do protótipo e o feedback. O código do projeto pode permanecer no repositório de desenvolvimento do grupo.

## Timeline

| Etapa | Prazo | Responsável |
| --- | --- | --- |
| Publicação do protótipo e atualização do README | Até **26 de dezembro** | Todos os elementos do grupo |
| Entrega da informação no Workshop do Moodle | Até **26 de dezembro** | Representante identificado do grupo |
| Criação de duas issues por projeto atribuído no GitHub | Até **5 de janeiro** | Cada aluno avaliador |
| Avaliação dos dois projetos atribuídos no Workshop do Moodle | Até **5 de janeiro** | Cada aluno avaliador |

## Instruções para o grupo

1. Preencher a ligação e as instruções acima antes do prazo de publicação.
2. Garantir que o protótipo está acessível aos avaliadores e indicar os passos necessários para o testar. Usar dados e contas próprios para demonstração; não publicar credenciais pessoais ou segredos.
3. Identificar os principais percursos de utilização que podem ser testados, as funcionalidades concluídas e as limitações.
4. Acompanhar as issues, esclarecer dúvidas e responder às observações de forma construtiva.

## Instruções para os avaliadores

1. Consultar este README e testar o protótipo através da ligação publicada.
2. Criar **duas issues por projeto atribuído**, até **5 de janeiro**, em **Issues > New issue**, usando o formulário disponível. Cada issue deve apresentar uma observação distinta e concreta. As observações podem incidir sobre utilização, clareza, funcionalidades, problemas e sugestões; não precisam de apontar para linhas de código.
3. Identificar o ecrã ou funcionalidade, explicar a observação e apresentar uma sugestão concreta quando aplicável. Juntar uma captura de ecrã se ajudar.
4. Consultar as issues existentes para evitar repetições. Os comentários podem complementar a discussão, mas não substituem a criação das duas issues exigidas por projeto.
5. Concluir a **avaliação de cada projeto no Workshop do Moodle até 5 de janeiro**, preenchendo as rubricas e o feedback e guardando cada avaliação. A criação das issues e a avaliação no Moodle são ambas obrigatórias.

Cada aluno avalia os **dois protótipos atribuídos** e não avalia o seu próprio grupo. No total, deve criar **quatro issues no GitHub** (duas por projeto) e concluir **duas avaliações no Workshop do Moodle**, até **5 de janeiro**.

## Avaliadores atribuídos a este protótipo

| Aluno | Grupo de origem |
| --- | --- |
| Maria Conceição | G06 |
| Pedro Sousa Esteves | G13 |
| Manuel Ferreira | G14 |
| Cristóvão Lavarinhas | G18 |
| Francisco Esteves | G26 |

## Acessos previstos

- Docente: administração.
- Elementos deste grupo: Admin neste repositório.
- Avaliadores atribuídos: Read, para consultar e criar ou comentar issues.
