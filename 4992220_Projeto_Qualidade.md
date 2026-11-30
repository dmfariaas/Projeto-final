# CAPA

CENTRO UNIVERSITÁRIO INTERNACIONAL UNINTER

Análise e Desenvolvimento de Sistemas

**Diego Monteiro de Farias**

RU 4992220

**ESTRATÉGIA DE QUALIDADE PARA PEDIDOS MULTICANAL: REDE RAÍZES DO NORDESTE**

Porto, Portugal

2026

# FOLHA DE ROSTO

CENTRO UNIVERSITÁRIO INTERNACIONAL UNINTER

Análise e Desenvolvimento de Sistemas

**Diego Monteiro de Farias**

RU 4992220

**ESTRATÉGIA DE QUALIDADE PARA PEDIDOS MULTICANAL: REDE RAÍZES DO NORDESTE**

Porto, Portugal

2026

Trabalho apresentado à disciplina Projeto Multidisciplinar, Trilha de Qualidade de Software, como atividade prática de avaliação.

Professor: Me. Rodrigo Nascimento.

# RESUMO

A finalização de pedidos em aplicativo, web, totem, balcão e retirada exige que o valor confirmado, o estoque e os pontos de fidelidade permaneçam consistentes quando o pagamento fica sem resposta ou a solicitação é reenviada. Para avaliar esse comportamento, a estratégia de qualidade foi aplicada a um protótipo web local da rede fictícia Raízes do Nordeste, com SQLite e pagamento simulado. Na execução inicial, o defeito D01 no fechamento de conexões no Windows causou 26 erros em 34 testes. Após a correção, os 72 testes automatizados da revisão 0.5 foram aprovados, com 54 em Python e 18 no navegador. Os cenários verificaram o cálculo do pedido, a separação de estoque entre unidades, as restrições de acesso previstas e a prevenção de efeitos duplicados no reenvio. No ensaio de carga com 200 pedidos e dez threads, o tempo médio de resposta foi de 61,121 ms e o percentil 95, de 149,676 ms. A operação comercial ainda depende de integrar serviços reais, medir a disponibilidade mensal, testar em aparelhos físicos e sob estresse em ambiente dedicado e validar o fluxo com usuários e representantes da operação.

**Palavras-chave:** qualidade de software; pedidos; rastreabilidade; testes; franquias.

# ABSTRACT

When an order is placed through an app, a website, a kiosk, a counter, or a pickup channel, the confirmed amount, stock levels, and loyalty points must remain consistent even if the payment service does not respond or the request is retried. To assess this behavior, the quality strategy was applied to a local web prototype for the fictional Raízes do Nordeste restaurant chain using SQLite and simulated payments. In the initial run, a defect in closing connections on Windows (D01) caused 26 errors across 34 tests. After the fix, all 72 automated tests for revision 0.5 passed, including 54 Python tests and 18 browser tests. The scenarios checked order totals, stock separation between locations, the specified access restrictions, and prevention of duplicate effects on retries. In a load test of 200 orders with ten threads, the mean response time was 61.121 ms and the 95th percentile was 149.676 ms. Commercial operation still requires integration with live services, monthly availability monitoring, testing on physical devices and under stress in a dedicated environment, and validation with users and operations representatives.

**Keywords:** software quality; orders; traceability; testing; franchises.

# SUMÁRIO

- 1 INTRODUÇÃO – p. 7
  - 1.1 Objetivo geral – p. 7
  - 1.2 Objetivos específicos – p. 7
  - 1.3 Referencial adotado – p. 8
  - 1.4 Natureza das evidências – p. 8
- 2 DOCUMENTO DE REQUISITOS – p. 9
  - 2.1 Escopo e premissas – p. 9
    - 2.1.1 Funcionalidade escolhida – p. 9
    - 2.1.2 Premissas de negócio – p. 10
    - 2.1.3 Fora do escopo – p. 10
  - 2.2 Operação multicanal – p. 10
    - 2.2.1 Partes interessadas – p. 11
    - 2.2.2 Prioridades – p. 11
  - 2.3 Requisitos funcionais – p. 11
    - 2.3.1 Regras complementares – p. 12
  - 2.4 Requisitos de qualidade – p. 12
    - 2.4.1 RQ01 Desempenho no ambiente local – p. 13
    - 2.4.2 RQ02 Disponibilidade operacional – p. 13
    - 2.4.3 RQ03 Controle de acesso e minimização – p. 13
    - 2.4.4 RQ04 Uso em dispositivos móveis – p. 13
    - 2.4.5 RQ05 Consistência e confiabilidade – p. 13
    - 2.4.6 RQ06 Observação do resultado – p. 14
    - 2.4.7 RQ07 Concorrência e preservação de estoque – p. 14
    - 2.4.8 RQ08 Testabilidade e manutenção – p. 14
    - 2.4.9 Justificativa das metas – p. 14
  - 2.5 Arquitetura e pontos de teste – p. 15
    - 2.5.1 Decisões e consequências – p. 16
  - 2.6 Caso de uso e estados do pedido – p. 17
    - 2.6.1 UC01 Finalizar pedido – p. 17
- 3 PLANO DE QUALIDADE – p. 19
  - 3.1 Processo e responsabilidades – p. 19
    - 3.1.1 Processo – p. 19
    - 3.1.2 Cronograma proposto para revisão e validação – p. 20
  - 3.2 Análise de riscos – p. 21
    - 3.2.1 Tratamento de defeitos – p. 22
  - 3.3 Privacidade e proteção de dados – p. 22
    - 3.3.1 Controles implementados e pendentes – p. 23
- 4 PLANO DE TESTES – p. 24
  - 4.1 Estratégia e ambiente – p. 24
    - 4.1.1 Ambiente e dados – p. 25
  - 4.2 Cenários de sistema – p. 25
    - 4.2.1 TS01 Pedido nos cinco canais – p. 25
    - 4.2.2 TS02 Pagamento recusado – p. 25
    - 4.2.3 TS03 Pagamento sem resposta – p. 26
    - 4.2.4 TS04 Repetição do pedido confirmado – p. 26
    - 4.2.5 TS05 Reutilização indevida da chave – p. 26
    - 4.2.6 TS06 Estoque insuficiente – p. 26
    - 4.2.7 TS07 Isolamento entre unidades – p. 27
    - 4.2.8 TS08 Fidelidade não selecionada – p. 27
    - 4.2.9 TS09 Cupom desconhecido – p. 27
    - 4.2.10 TS10 Quantidade zero – p. 27
    - 4.2.11 TS11 Carrinho vazio – p. 27
    - 4.2.12 TS12 Unidade ou canal inválido – p. 28
    - 4.2.13 TS13 Produto indevido – p. 28
    - 4.2.14 TS14 Persistência e repetição – p. 28
    - 4.2.15 TS15 Fidelidade entre unidades – p. 28
    - 4.2.16 TS16 Resposta inesperada da integração – p. 28
    - 4.2.17 TS17 Eventos e TS18 pedido inexistente – p. 29
    - 4.2.18 PR01 a PR12 Resolução de pendências – p. 29
  - 4.3 Validações complementares e humanas – p. 30
    - 4.3.1 Concorrência e segurança – p. 30
    - 4.3.2 UAT01 Protocolo de aceitação e usabilidade – p. 30
    - 4.3.3 Estresse e recuperação – p. 31
    - 4.3.4 Recuperação e conclusão pela interface – p. 31
- 5 PLANILHA DE MÉTRICAS – p. 33
  - 5.1 Coleta e responsabilidade – p. 33
- 6 RELATÓRIO FINAL DE CONFORMIDADE – p. 34
  - 6.1 Matriz de rastreabilidade – p. 34
    - 6.1.1 Cobertura funcional utilizada no indicador – p. 34
  - 6.2 Resultados e parecer – p. 35
    - 6.2.1 Execução final – p. 35
    - 6.2.2 Defeito D01 e regressão – p. 36
    - 6.2.3 Correções de execução – p. 36
    - 6.2.4 Parecer – p. 37
  - 6.3 Evidências da interface em computador – p. 38
  - 6.4 Evidências da interface móvel e privacidade – p. 39
  - 6.5 Catálogo e reprodução das evidências – p. 40
    - 6.5.1 Reprodução local – p. 41
- 7 CONCLUSÃO – p. 42
- REFERÊNCIAS – p. 43
- DECLARAÇÃO DE USO DE INTELIGÊNCIA ARTIFICIAL – p. 44

# 1 INTRODUÇÃO

No cenário de dois baiões e um suco, o cupom RAIZES10 reduz o total para R$ 52,20. A confirmação deve atualizar o estoque da unidade selecionada e, se o cliente aderir à fidelidade, creditar 52 pontos. Se a resposta ao cliente se perde após a gravação, o reenvio com a mesma chave deve recuperar o pedido original e preservar os saldos.

A avaliação concentra-se na falta de resposta do pagamento, na disputa pelo estoque e na repetição do pedido. Em cada caso, os testes comparam a indicação exibida ao cliente com o estado do pedido e os saldos registrados no banco.

Os cinco componentes previstos no roteiro da disciplina organizam essa verificação, desde o Documento de Requisitos e os Planos de Qualidade e de Testes até a Planilha de Métricas e o Relatório Final de Conformidade (Nascimento, 2026).

**Demonstração online:** https://dmfariaas.github.io/raizes-do-nordeste/

## 1.1 Objetivo geral

Definir e avaliar uma estratégia de qualidade para concluir pedidos nos cinco canais, verificar a consistência entre valor, pagamento, estoque e fidelidade e identificar as condições de implantação.

## 1.2 Objetivos específicos

- Definir oito requisitos funcionais e oito requisitos de qualidade aplicados à funcionalidade escolhida.
- Descrever arquitetura, responsabilidades, falhas relevantes e pontos de teste.
- Executar testes positivos, negativos, de integração, sistema, regressão, segurança e concorrência no recorte implementado.
- Planejar testes com usuários, medições de disponibilidade e testes de estresse progressivo.
- Vincular requisitos, cenários, resultados e evidências em uma matriz de rastreabilidade.

## 1.3 Referencial adotado

A descrição pública do modelo ISO/IEC 25010:2023 serviu para estruturar os requisitos de desempenho, confiabilidade, segurança e uso da interface. A avaliação foi delimitada aos aspectos verificáveis no protótipo local (ISO, 2023).

A seção 1.4.4 do Certified Tester Foundation Level (CTFL), versão 4.0.1, orientou a rastreabilidade entre requisitos, testes, resultados e defeitos (ISTQB, 2024). As metas de resposta e disponibilidade foram definidas para o projeto. Sua aplicação em produção depende de reavaliação com a infraestrutura e a carga previstas.

## 1.4 Natureza das evidências

A avaliação utilizou a API local em 127.0.0.1 e o banco SQLite. As respostas simuladas permitem reproduzir uma recusa ou a ausência de resposta e conferir os saldos. O Quadro 1 distingue as execuções registradas, as condições simuladas e as validações planejadas.

Quadro 1 – Classificação das evidências

| Classificação | Significado neste trabalho |
|---|---|
| Executado | Teste do código ou da interface neste computador, com registro do resultado. |
| Simulado | Dados de negócio, identidades e respostas do pagamento são fictícios. Os testes com esses elementos foram executados. |
| Planejado | Procedimento definido, ainda sem coleta ou participação humana. Não é contabilizado como aprovado. |

Fonte: especificação e registros de verificação do projeto (2026).

# 2 DOCUMENTO DE REQUISITOS

Ao fechar uma compra, a mensagem exibida ao cliente deve corresponder ao pedido gravado, à baixa no estoque da unidade e aos pontos concedidos. Os requisitos definem essas relações e os critérios para verificá-las no protótipo.

## 2.1 Escopo e premissas

A avaliação acompanha a compra da escolha da unidade até o resultado do pagamento. O cardápio de três itens, as duas unidades e as respostas controladas permitem repetir as tentativas e conferir os saldos.

### 2.1.1 Funcionalidade escolhida

**Finalizar um pedido com pagamento simulado.** Um reenvio pode manter o total correto na tela e ainda provocar duas baixas de estoque. Para detectar esse tipo de falha, os testes comparam o valor e o estado exibidos ao cliente com o pedido, o estoque e os pontos registrados no banco.

O Quadro 2 apresenta os limites do protótipo.

Quadro 2 – Delimitação do escopo

| Incluído | Limite adotado |
|---|---|
| Unidades e cardápio | Recife (REC) e João Pessoa (JPA), com três produtos fictícios. |
| Pedidos | Entre um e três produtos diferentes, com quantidade inteira de 1 a 10 por produto. |
| Promoção | RAIZES10 dá 10% de desconto no subtotal, sem acumular cupons. |
| Pagamento | Respostas controladas: aprovado, recusado e sem resposta. A pendência pode receber aprovação ou recusa simulada. Nenhuma cobrança. |
| Estoque e pontos | Estoque separado por unidade e pontos ligados a uma identidade fictícia comum às unidades. |
| Demonstração | Interface web responsiva, API local e banco SQLite. |

Fonte: especificação e registros de verificação do projeto (2026).

### 2.1.2 Premissas de negócio

O baião custa R$ 25,00, a tapioca R$ 12,00 e o suco R$ 8,00 no cardápio fictício. Se o cliente aderir à fidelidade, recebe um ponto por real inteiro do total confirmado. Cancelamento, estorno, validade de pontos e administração de promoções ficam para outra versão.

Os testes isolados usam dez unidades de cada produto. A demonstração usa cem, e o teste de carga, dez mil. Cada execução tem banco próprio, de modo que um pedido feito na demonstração não mude o saldo esperado pelos testes automatizados.

### 2.1.3 Fora do escopo

O protótipo cobre o fluxo de compra descrito no Quadro 2. Integrações de pagamento, logística e marketing, instalações físicas e suporte comercial ficam fora desse recorte. O servidor da versão avaliada atende no próprio computador. Os scripts do pacote permitem repetir a demonstração.

## 2.2 Operação multicanal

O cálculo da compra e a atualização dos saldos são comuns aos cinco canais. As condições de uso variam. No celular, o pedido pode ser interrompido pela conexão. No totem, a sessão precisa ser limpa para o próximo cliente. O Quadro 3 registra essas diferenças.

Quadro 3 – Características dos canais de atendimento

| Canal | Uso previsto | Variação que precisa ser considerada |
|---|---|---|
| APP | Cliente monta e confirma o pedido no celular. | Toque, tela pequena, interrupção da conexão e retomada. |
| WEB | Cliente utiliza navegador em computador ou celular. | Redimensionamento, teclado e atualização da página. |
| TOTEM | Cliente faz o pedido em equipamento compartilhado. | Limpeza da sessão ao final e ausência de dados do cliente anterior. |
| BALCÃO | Operador registra o pedido presencial. | Restrição à unidade de trabalho e confirmação verbal dos itens. |
| PICKUP | Cliente ou operador acompanha a retirada. | Local e código de retirada claros, com conferência pela unidade correta. |

Fonte: especificação e registros de verificação do projeto (2026).

A API grava o canal junto ao pedido e aplica as mesmas regras de negócio em todos eles. O ciclo completo de retirada, a limpeza da sessão do totem, o aplicativo nativo e a autenticação de operadores estão previstos na especificação e no plano de aceitação.

### 2.2.1 Partes interessadas

Quem compra precisa conferir o valor, entender o pagamento e ter seus dados protegidos. Na unidade, a equipe deve localizar os próprios pedidos e conferir o estoque antes do preparo. A gestão usa regras e indicadores comuns para comparar unidades. Para a equipe técnica, os registros ajudam a reproduzir problemas e confirmar correções.

### 2.2.2 Prioridades

Uma segunda baixa de estoque ou um pedido visível para a pessoa errada têm efeito direto na operação. Por isso, preservar os saldos, impedir duplicação e restringir consultas vêm primeiro. Clareza da tela, tempo de resposta e rastreabilidade ajudam a usar e verificar o fluxo.

Quando o provedor deixa de responder, fica incerto se a cobrança foi processada. Na demonstração, a falta de resposta deixa o pedido em PENDENTE. A interface permite simular aprovação ou recusa e conferir o que muda no banco. A consulta ao provedor e a conciliação automática ficam para a implantação comercial.

## 2.3 Requisitos funcionais

Os oito requisitos têm prioridade alta porque definem o que o fluxo precisa garantir ao receber, confirmar ou consultar uma compra. As regras foram propostas para o estudo. O Quadro 4 traz um critério de aceitação verificável para cada uma.

Quadro 4 – Requisitos funcionais e critérios de aceitação

| ID | Comportamento e critério de aceitação |
|---|---|
| RF01 | Selecionar unidade e canal. Aceitar apenas REC/JPA e os cinco canais previstos. Valores desconhecidos são rejeitados antes da gravação. |
| RF02 | Validar o carrinho. Exigir de 1 a 3 produtos distintos, conhecidos, com quantidade inteira de 1 a 10. O serviço rejeita carrinho vazio, produto repetido ou quantidade inválida antes de criar o pedido. |
| RF03 | Calcular valores no serviço. Com dois baiões e um suco, o subtotal é de R$ 58,00. O cupom RAIZES10 concede desconto de R$ 5,80, resultando no total de R$ 52,20. Cupom desconhecido é rejeitado. |
| RF04 | Registrar resultado simulado. A aprovação produz CONFIRMADO, a recusa produz RECUSADO e a ausência de resposta produz PENDENTE. A pendência pode ser aprovada ou recusada pelo simulador, com nova conferência do estoque antes de confirmar. O usuário recebe mensagem correspondente. |
| RF05 | Atualizar estoque somente na confirmação. Recusa, pendência ou erro não reduzem o estoque. A compra em uma unidade preserva o saldo da outra. |
| RF06 | Creditar fidelidade opcional uma única vez. Um pedido confirmado de R$ 52,20 concede 52 pontos se o cliente escolher a fidelidade. Nos demais casos, zero pontos. |
| RF07 | Impedir pedido duplicado. O sistema recupera o pedido original quando recebe a mesma identidade, unidade, chave e conteúdo. Chave reutilizada com conteúdo diferente retorna conflito. A interface conserva a solicitação durante a recarga da mesma aba para permitir sua repetição sem nova compra. |
| RF08 | Consultar pedido com autorização. O cliente consulta o próprio pedido, e o operador consulta apenas pedidos da sua unidade. Outros acessos são negados. A API de demonstração expõe somente o cliente fictício. |

### 2.3.1 Regras complementares

O desconto é arredondado ao centavo, e todos os valores são armazenados como centavos inteiros para evitar imprecisão no cálculo. A chave de idempotência tem de 8 a 80 caracteres, entre letras, números, hífen e sublinhado. O serviço associa a chave ao cliente e à unidade.

## 2.4 Requisitos de qualidade

O valor correto é uma parte da avaliação. O serviço também precisa proteger os registros, manter os saldos sob concorrência e permitir que os testes sejam repetidos. As metas abaixo definem como verificar cada característica e indicam onde a coleta ainda está pendente.

### 2.4.1 RQ01 Desempenho no ambiente local

O ensaio EV02 mede 200 pedidos por HTTP local, em dez threads, depois de cinco chamadas de aquecimento. Cada tempo vai do envio à leitura completa da resposta. O critério exige todas as respostas esperadas e média e p95 abaixo de 2.000 ms. A meta vale para a carga local.

### 2.4.2 RQ02 Disponibilidade operacional

Para apurar a meta de 99,5% ao mês, um monitor externo deve consultar a API uma vez por minuto. O cálculo divide as respostas disponíveis pelas checagens previstas no mês, contando manutenções e lacunas de coleta no denominador. As lacunas também devem ser registradas. **Situação.** Não medido. EV06 prevê a série de um mês completo.

### 2.4.3 RQ03 Controle de acesso e minimização

Nos casos SE01, SE02, API02 e API04, a API deve bloquear todas as consultas indevidas e rejeitar todo pedido que inclua campos pessoais fora do previsto. Os retornos são HTTP 401, 403 ou 422, conforme o caso. O EV01 registra os testes com sessão de demonstração. A autenticação comercial segue pendente.

### 2.4.4 RQ04 Uso em dispositivos móveis

O teste UI05 (EV03) conferiu a interface em 360, 390 e 768 pixels. O critério exige ausência de rolagem horizontal e controles de quantidade de pelo menos 44 por 44 pixels. O teste com pessoas segue pendente. Em UAT01 (EV05 prevista), ao menos 9 de 10 participantes devem concluir a compra em até 120 segundos, sem ajuda do moderador.

### 2.4.5 RQ05 Consistência e confiabilidade

Um reenvio deve recuperar a compra sem criar outro pedido, baixar estoque ou creditar pontos de novo. Recusas, pendências e erros de integração preservam os saldos. TS02 a TS07, TS15, TS16, CC01 e os cenários PR comparam os saldos e estados esperados aos registros do SQLite, inclusive após a resolução simulada. A evidência está em EV01.

### 2.4.6 RQ06 Observação do resultado

A criação do pedido gera um evento. Quando uma pendência passa a CONFIRMADO ou RECUSADO, a mudança gera outro. Reenviar a compra ou a decisão preserva essa contagem. Os casos TS04, TS17 e PR conferem a quantidade de eventos e seus campos: sequência, código do pedido, unidade, estado e instante (EV01). Em produção, um código vinculável a uma pessoa pode ser dado pessoal.

### 2.4.7 RQ07 Concorrência e preservação de estoque

No CC02, cinquenta pedidos em vinte threads disputam dez unidades. Devem ocorrer dez confirmações e quarenta rejeições por falta de estoque, sem saldo negativo. No CC01, cinquenta reenvios da mesma chave devem resultar em um pedido. A meta exige essas contagens e zero erros técnicos (EV01). A escala horizontal permanece como proposta.

### 2.4.8 RQ08 Testabilidade e manutenção

Cada um dos oito requisitos funcionais deve ter ao menos um teste automatizado, e a suíte precisa rodar com banco novo e sem serviços externos. O indicador divide os requisitos que têm teste pelos oito definidos. A meta é chegar a 100% de cobertura funcional e repetir a suíte na versão identificada (EV01, EV03 e EV04). Essa medida cobre requisitos. Linhas e ramos de código exigem outra métrica.

### 2.4.9 Justificativa das metas

Para consistência, basta uma baixa indevida ou um pedido duplicado para quebrar a regra. As metas de tempo e disponibilidade partem dos exemplos do roteiro e precisam ser revistas com a carga e a infraestrutura de uma operação comercial.

## 2.5 Arquitetura e pontos de teste

A interface apresenta a compra, a API recebe as requisições e a aplicação coordena as regras e a persistência. A separação ajuda a descobrir se uma falha apareceu na tela, no processamento ou na gravação. A Figura 1 mostra como as partes se conectam.

Figura 1 – Arquitetura do protótipo local

Interface → API → Aplicação → Domínio. Aplicação → SQLite e PaymentMock.

Fonte: código do protótipo e documentação do projeto (2026).

O Quadro 5 relaciona cada camada às responsabilidades e aos testes correspondentes.

Quadro 5 – Responsabilidades das camadas do protótipo

| Camada | Responsabilidade e verificação |
|---|---|
| Interface | index.html apresenta cardápio, resumo e estados, preserva a sessão da aba e permite concluir uma pendência simulada. Os cenários UI verificam interação, mensagens, privacidade, layout e recuperação de falhas. |
| API | api.py recebe JSON, verifica sessão, limita o tamanho e traduz erros. API01 a API08 verificam criação, consulta, resolução simulada e tratamento de falhas locais. |
| Aplicação | service.py coordena pedido, estoque, pontos, repetição, resolução simulada e consulta autorizada. TS, SE e PR verificam os fluxos. |
| Domínio | domain.py valida entradas e calcula valores. TU01 a TU06 verificam limites e regras. |
| Infraestrutura | repository.py cria e acessa o SQLite. PaymentMock fornece resultados controlados. CC e TS16 verificam concorrência e falhas. |

Fonte: especificação e registros de verificação do projeto (2026).

### 2.5.1 Decisões e consequências

**SQLite e transações.** Um banco local simplifica a instalação. A mesma transação reúne pedido, baixa de estoque, pontos e evento. O custo é a fila de escritas: o SQLite grava uma por vez, e esse limite precisa ser revisto se a carga aumentar.

**Pagamento simulado.** O PaymentMock permite repetir aprovações, recusas e ausências de resposta sem cobrar ninguém. Nos testes, isso deixa sob controle a resposta de cada tentativa. Com uma operadora real, ainda seria preciso medir a latência e avaliar a disponibilidade e a segurança.

O servidor identifica um reenvio pelo cliente, pela unidade e pela chave. Se o conteúdo for igual, recupera o pedido original. A interface guarda o rascunho, o resultado e o envio pendente na sessão da aba. Recarregar a página no mesmo endereço permite retomar a compra quando esse armazenamento está disponível. Fechar a aba, limpar os dados ou mudar a porta pode interromper a recuperação. Uma chave nova inicia outra compra.

Ao aprovar uma pendência na tela, o serviço confere o estoque de novo. A baixa e os pontos entram na mesma transação. Se faltar estoque, a pendência permanece e pode ser recusada. Repetir a decisão recupera o resultado, e tentar o oposto gera conflito. Na produção, a decisão dependeria da conciliação com a operadora.

Para atender os canais em produção, a proposta prevê API sem estado, banco transacional e confirmação idempotente. Como a cobrança externa pode falhar antes ou depois da gravação, a reserva de estoque e a conciliação precisam tratar essas duas situações. A transação local cobre os registros do SQLite.

## 2.6 Caso de uso e estados do pedido

O UC01 segue a compra da escolha dos itens à resposta na tela e indica quando estoque e pontos podem mudar.

### 2.6.1 UC01 Finalizar pedido

**Ator principal:** cliente. **Atores de apoio:** operador da unidade e serviço de pagamento simulado. **Pré-condições:** unidade válida, catálogo carregado e sessão local disponível. **Pós-condição de sucesso:** um pedido confirmado, estoque atualizado e pontos opcionais creditados uma vez.

1. O cliente seleciona a unidade e o canal e adiciona os produtos.
2. A interface apresenta subtotal, desconto e total para conferência.
3. Ao confirmar, o cliente envia o pedido com uma chave de repetição.
4. O serviço valida os dados e verifica se a chave já foi utilizada.
5. Para um pedido novo, o serviço confere o estoque e calcula o valor no servidor.
6. O gateway simulado produz um resultado.
7. A aplicação grava o pedido e o evento. Estoque e pontos mudam somente quando o estado é CONFIRMADO.
8. A interface apresenta confirmação, recusa ou pendência.
9. Se houver pendência, o cliente pode escolher uma aprovação ou recusa simulada. A confirmação exige estoque disponível. A recusa preserva estoque e pontos.

O Quadro 6 especifica as respostas esperadas para as condições do pedido.

Quadro 6 – Condições e resultados do pedido

| Condição | Resultado esperado |
|---|---|
| Dados inválidos | Erro específico, sem pedido gravado. |
| Estoque insuficiente | SEM_ESTOQUE, HTTP 409, sem alteração parcial. |
| Mesma chave e mesmo conteúdo | Retorno do pedido original, HTTP 200, sem nova operação. |
| Mesma chave e conteúdo diferente | CHAVE_REUTILIZADA, HTTP 409. |
| Pagamento aprovado | CONFIRMADO, com HTTP 201 para pedido novo. |
| Pagamento recusado | RECUSADO, sem baixa ou pontos. Não há cobrança. |
| Pagamento sem resposta | PENDENTE, sem baixa ou pontos. Aprovação ou recusa simulada disponível. |
| Aprovação de pendência | CONFIRMADO após nova conferência de estoque, com baixa e pontos uma única vez. |
| Aprovação de pendência sem estoque | SEM_ESTOQUE, HTTP 409. O pedido permanece PENDENTE, sem alterações parciais. |
| Recusa de pendência | RECUSADO, sem baixa ou pontos. |
| Decisão já concluída | A mesma decisão recupera o resultado. Uma decisão oposta retorna HTTP 409. |

Fonte: especificação e registros de verificação do projeto (2026).

Resolver uma pendência conserva o código do pedido e acrescenta o evento da mudança de estado. Repetir a decisão recupera o resultado, sem outra baixa, crédito ou evento. Em uma integração real, a confirmação depende de resposta verificável do provedor, e o reenvio deve preservar a cobrança original.

# 3 PLANO DE QUALIDADE

O plano usa requisitos, testes e registros para avaliar a versão demonstrativa. EV01 a EV04 e EV07 a EV08 documentam as execuções e os arquivos verificados. O aceite de negócio e as avaliações que dependem de participantes seguem pendentes.

## 3.1 Processo e responsabilidades

Uma mudança no comportamento do pedido exige novos testes. Os critérios abaixo definem quando iniciar e encerrar a verificação local. O Quadro 7 indica os responsáveis pelas atividades de validação.

### 3.1.1 Processo

O ponto de partida é o resultado esperado do pedido. A análise de riscos ajuda a decidir quais cenários testar primeiro, sempre com vínculo entre requisito, teste e evidência. Uma falha registrada passa por investigação, correção e reteste. Antes de liberar a versão, é preciso revisar os riscos que os controles ainda deixam em aberto.

**Início dos testes.** Identificar requisitos e versão do código, preparar dados fictícios e isolar o banco para executar o fluxo com pagamento simulado. **Encerramento da verificação local.** A suíte automatizada precisa passar, as evidências devem estar legíveis e as pendências, registradas. Qualquer defeito crítico conhecido no fluxo impede a liberação da demonstração. Esses critérios valem para o protótipo. O CTFL orientou a estrutura dos critérios, dos retestes e dos registros de defeitos (ISTQB, 2024, seções 2.2.3, 5.1.3 e 5.5).

O Quadro 7 indica quem deve acompanhar cada atividade. QA (Quality Assurance) é o papel de garantia da qualidade. A participação dos representantes de negócio continua pendente.

Quadro 7 – Papéis e responsabilidades previstos

| Papel previsto | Responsabilidade |
|---|---|
| Responsável pelo projeto | Revisar requisitos, acompanhar validações e registrar alterações. |
| QA | Elaborar cenários, coletar evidências e avaliar conformidade. |
| Desenvolvimento | Implementar regras, corrigir defeitos e manter os testes. |
| Representante da franquia | Validar regras operacionais e conduzir o aceite de negócio. Participação pendente. |
| Responsável por privacidade | Revisar tratamentos, bases legais e procedimentos de atendimento. Papel previsto, não designado. |

Fonte: planejamento do projeto (2026).

### 3.1.2 Cronograma proposto para revisão e validação

O Quadro 8 organiza a revisão e a validação em quatro etapas, com uma entrega prevista para cada uma.

Quadro 8 – Cronograma proposto de validação

| Etapa | Atividade | Saída |
|---|---|---|
| Semana 1 | Estudo do roteiro, revisão de premissas e requisitos. | Escopo e critérios revisados. |
| Semana 2 | Revisão da arquitetura e repetição dos testes. | Evidências próprias e registro de problemas. |
| Semana 3 | UAT, usabilidade, dispositivos e estresse. | Registros das sessões e limites de capacidade. |
| Semana 4 | Análise das métricas, revisão do texto e da entrega. | Relatório revisado e pendências resolvidas. |

Fonte: planejamento do projeto (2026).

As semanas indicam a ordem proposta das atividades. A data de cada execução consta no respectivo registro de evidência.

## 3.2 Análise de riscos

O pedido duplicado e o estoque negativo receberam a maior prioridade porque afetam diretamente os saldos e a confirmação da compra. Com base no CTFL, a análise multiplica P (probabilidade) por I (impacto), ambos em escala de 1 a 3 (ISTQB, 2024, seção 5.2). Para esses dois riscos, P3 × I3 resulta em 9. As notas expressam estimativas do projeto. O Quadro 9 relaciona os controles aos riscos que deverão ser reavaliados antes da implantação.

Quadro 9 – Riscos, controles e ações residuais

| Risco e prioridade | Prevenção e evidência | Limitação ou ação residual |
|---|---|---|
| RS01 Pedido duplicado. P3 × I3 = 9. | Comparação de chave e conteúdo, com a solicitação preservada na sessão da aba. TS04, TS05, CC01 e recuperação na interface. | Fechar a aba, limpar o armazenamento ou mudar a porta pode encerrar a retomada. Uma chave nova identifica outra compra. |
| RS02 Estoque negativo. P3 × I3 = 9. | Transação e verificação antes da baixa. TS06 e CC02. | Concorrência distribuída e reserva com pagamento externo ainda não validadas. |
| RS03 Pagamento incerto. P2 × I3 = 6. | Estado PENDENTE sem baixa ou pontos. Resolução simulada com nova validação de estoque. TS03, UI04 e PR. | Implementar consulta ao provedor, reserva e conciliação automática antes de produção. |
| RS04 Acesso cruzado. P2 × I3 = 6. | Regra por identidade/unidade. SE01, SE02 e API02. | Autenticação comercial, papéis e ciclo de sessão pendentes. |
| RS05 Lentidão em pico. P3 × I2 = 6. | Medição local e teste de concorrência. EV02. | O SQLite serializa as escritas. Executar o teste de estresse e dimensionar o banco e o serviço. |
| RS06 Exposição de dados. P2 × I3 = 6. | Dados fictícios, campos permitidos e eventos mínimos. TU06, API04, TS17. | Definir retenção, direitos, criptografia e responsáveis na implantação. |
| RS07 Evidência inacessível. P2 × I2 = 4. | Capturas e resultados incorporados ao PDF. | Conferir a legibilidade do PDF e o acesso às referências externas citadas. |

Fonte: planejamento do projeto (2026).

### 3.2.1 Tratamento de defeitos

Outra pessoa precisa conseguir repetir a falha a partir do registro. Para isso, anotar identificador, versão, passos, resultados esperado e observado, evidência, gravidade e situação. Cobrança indevida, perda de pedido e exposição de dados bloqueiam a liberação. Depois de corrigir, repetir o cenário e os testes de regressão relacionados. Antes de abrir defeitos separados, verificar se os erros observados têm uma causa comum.

## 3.3 Privacidade e proteção de dados

A demonstração usa identidades e dados de negócio fictícios. O aviso informa a finalidade, o armazenamento local e a simulação de pagamento. A interface dispensa nome, telefone, CPF e cartão, e a API rejeita campos extras. A opção de fidelidade é facultativa e começa desmarcada.

Para uso real, a LGPD exige definir a finalidade, coletar o necessário e informar a pessoa sobre o uso de seus dados. A execução do pedido pode se apoiar na hipótese contratual, conforme o contexto. Quando a base legal for o consentimento, a autorização deve ser específica. A pessoa também tem direitos de acesso e correção (Brasil, 2018, arts. 6, 7, 8, 9 e 18).

O Quadro 10 reúne as decisões propostas para os tratamentos de dados.

Quadro 10 – Tratamentos de dados e decisões propostas

| Tratamento previsto | Decisão proposta e situação |
|---|---|
| Pedido e retirada | Coletar somente dados necessários à compra e identificação da retirada. No protótipo, usar código fictício. |
| Fidelidade | Participação opcional e informação clara sobre a regra. Em produção, definir cadastro, finalidade e hipótese legal específica. |
| Marketing | Não implementado nem vinculado à compra. Se adotado com consentimento, solicitar autorização separada, específica e revogável. |
| Eventos técnicos | Registrar código do pedido, unidade, estado e instante. Restringir acesso e revisar prazo de retenção. |
| Direitos do titular | Planejar canal de solicitação, verificação de identidade, registro e atendimento. Não implementado. |
| Retenção | Na demonstração, os pedidos permanecem no banco local até sua exclusão. O navegador conserva a compra na sessão da aba para retomada. Em produção, definir prazos conforme a finalidade e as obrigações aplicáveis. |

Fonte: planejamento do projeto (2026).

### 3.3.1 Controles implementados e pendentes

A API confere o token de demonstração, limita o corpo da requisição a 16 KB e rejeita campos extras. As consultas ao banco são parametrizadas, e a interface exibe os resultados como texto, sem executar HTML recebido.

**Gestão de consentimento.** Pendente (não implementado no protótipo). A demonstração avisa que os dados são fictícios e deixa a fidelidade desmarcada. Para uso real, será preciso definir as finalidades, inclusive para marketing, os prazos de retenção e o atendimento aos titulares, além de registrar consentimentos e permitir revogação quando aplicável.

HTTPS comercial, identidade real, criptografia em repouso e eliminação automatizada também estão pendentes. O token atual pertence à sessão de demonstração local. O uso de dados pessoais depende da implantação dos controles e da avaliação de conformidade.

# 4 PLANO DE TESTES

Se a resposta do pagamento se perde ou falta um item no estoque, o serviço precisa saber o que já aconteceu antes de avançar. Os testes cobrem esses casos, além de cálculo, reenvio e acesso indevido. Cada cenário registra a entrada e o resultado esperado, com um código para localizar a verificação.

## 4.1 Estratégia e ambiente

O Quadro 11 apresenta os tipos de teste e a situação de cada validação.

Quadro 11 – Tipos de teste e situação da validação

| Tipo exigido | Aplicação e situação |
|---|---|
| Unitário | TU01 a TU06: validações, valores e limites. Executado. |
| Integração | Aplicação, SQLite e PaymentMock, incluindo falha do gateway em TS16. Executado. |
| Sistema | TS01 a TS18 sobre o recorte local. Os pedidos passam por HTTP. TS14 também recria o serviço e TS18 consulta diretamente a regra. UI01 a UI04 completam o fluxo com navegador. |
| Regressão | Reexecução da suíte, RG01 a RG04 e UI07 a UI18 após as correções de execução e recuperação. Executado. |
| Aceitação UAT | Aceitação com representantes do cliente e da operação. Piloto e UAT completo pendentes (seção 4.3.2). |
| Usabilidade | Observação de dez participantes, com registro de tempo, conclusão e dificuldades. Planejado. |
| Desempenho | EV02: carga local executada (200 pedidos, 10 threads). Estresse acadêmico: Planejado / Não executado (seção 4.3.3). |
| Segurança | Isolamento de consulta, sessão local, campos extras e entradas indevidas. Executado no recorte, sem constituir auditoria completa. |
| Responsividade em telas móveis | Google Chrome em 360, 390 e 768 px, com verificação de rolagem horizontal e controles de toque. Executado. Aparelhos físicos pendentes. |

Fonte: especificação e registros de verificação do projeto (2026).

### 4.1.1 Ambiente e dados

As execuções de 28 de setembro de 2026 usaram Python 3.14.7 no Windows AMD64, com a biblioteca padrão, e Google Chrome 154.0.8037.58 via Playwright. No SQLite, as escritas são serializadas. Cada teste integrado começa com um banco temporário novo. No teste de persistência, o banco é reaproveitado entre as etapas para conferir a recuperação.

Dois baiões e um suco, com o cupom RAIZES10 e fidelidade marcada em REC, formam o pedido padrão. Se o pagamento é aprovado, o total fica em R$ 52,20 e o pedido gera 52 pontos. Cada cenário altera uma condição dessa entrada. Como o código do pedido nasce na execução, o teste confere se ele foi criado ou recuperado.

## 4.2 Cenários de sistema

EV01 reúne os resultados de TS01 a TS18. Além da resposta ao cliente, os casos conferem, quando aplicável, o que ficou gravado no banco: o pedido, o estoque, os pontos e os eventos.

### 4.2.1 TS01 Pedido nos cinco canais

**Entrada:** pedido padrão, com uma chave diferente para cada canal. **Pré-condição:** dez unidades por produto em Recife. **Passos:** enviar uma compra via HTTP para cada canal e consultar o estoque. **Esperado:** cinco pedidos CONFIRMADOS, R$ 52,20 cada, canal preservado e zero baiões restantes. **Obtido:** aprovado na execução registrada em EV01. O cenário verifica se a regra de compra se mantém nos cinco canais. O uso de cinco aplicativos distintos não foi avaliado.

### 4.2.2 TS02 Pagamento recusado

**Entrada:** pedido padrão com pagamento declined. **Passos:** confirmar e consultar estoque e pontos. **Esperado:** RECUSADO, dez baiões em estoque e zero pontos de fidelidade. **Obtido:** aprovado, EV01. O cenário verifica se a recusa preserva os saldos anteriores à tentativa. UI03 confere também a mensagem Pagamento recusado no navegador.

### 4.2.3 TS03 Pagamento sem resposta

**Entrada:** pedido padrão com pagamento timeout, enviado duas vezes com a mesma chave. **Esperado:** PENDENTE nas duas respostas, mesmo ID, estoque integralmente preservado e nenhum crédito de pontos. **Obtido:** aprovado, EV01. UI04 verifica se a interface informa a pendência e bloqueia a repetição da compra. Os controles de resolução simulada permitem concluir esse pedido. A ausência de resposta é produzida pelo simulador. O teste não envolve espera por um serviço externo real.

### 4.2.4 TS04 Repetição do pedido confirmado

**Entrada:** pedido padrão confirmado, repetido cinco vezes sem mudança de chave. **Passos:** comparar as respostas e consultar pedidos, saldo e eventos. **Esperado:** um único pedido, um evento, 52 pontos e retorno do ID original. **Obtido:** aprovado, EV01. A mesma solicitação pode chegar novamente ao serviço, mas seu reenvio deve recuperar o resultado já registrado, sem repetir os efeitos da compra.

### 4.2.5 TS05 Reutilização indevida da chave

**Entrada:** confirmar o pedido padrão e reenviar a mesma chave após remover o cupom. **Esperado:** CHAVE_REUTILIZADA, HTTP 409, e apenas o pedido original no banco. **Obtido:** aprovado, EV01. Retirar o cupom altera o valor da compra. Por isso, a chave do pedido anterior não pode autorizar essa mudança silenciosamente.

### 4.2.6 TS06 Estoque insuficiente

**Pré-condição:** dez baiões disponíveis. **Entrada:** um pedido de dez baiões e, depois, outro pedido padrão com nova chave. **Esperado:** o primeiro confirma e o segundo retorna SEM_ESTOQUE, HTTP 409. O segundo pedido não reduz o estoque de suco. **Obtido:** aprovado, EV01. A conferência do suco verifica se a falta de um item impede a baixa parcial dos demais produtos do pedido.

### 4.2.7 TS07 Isolamento entre unidades

**Entrada:** pedido padrão na unidade REC. **Passos:** consultar o estoque de baião nas duas unidades. **Esperado:** oito unidades em Recife e dez em João Pessoa. **Obtido:** aprovado, EV01. Embora a fidelidade acompanhe a identidade do cliente entre unidades, cada restaurante mantém seu próprio estoque.

### 4.2.8 TS08 Fidelidade não selecionada

**Entrada:** pedido padrão com loyalty igual a falso. **Esperado:** CONFIRMADO, total R$ 52,20 e zero pontos. **Obtido:** aprovado, EV01. A compra deve ser concluída mesmo que o cliente não participe da fidelidade. UI06 verifica que essa opção começa desmarcada na interface.

### 4.2.9 TS09 Cupom desconhecido

**Entrada:** pedido padrão com cupom DESCONTO999. **Esperado:** CUPOM_INVALIDO, HTTP 422, mensagem explicativa e nenhum pedido criado. **Obtido:** aprovado, EV01. UI02 complementa a verificação ao conferir a mensagem apresentada no navegador.

### 4.2.10 TS10 Quantidade zero

**Entrada:** um suco com quantidade zero. **Esperado:** QUANTIDADE_INVALIDA, HTTP 422, com mensagem de que a quantidade deve ser inteira, de 1 a 10. **Obtido:** aprovado, EV01. TU03 também verifica valores negativos e fracionários, texto, valores booleanos e os limites de 1 e 10.

### 4.2.11 TS11 Carrinho vazio

**Entrada:** lista de itens vazia. **Esperado:** CARRINHO_INVALIDO, HTTP 422, sem compra. **Obtido:** aprovado, EV01. Na interface, UI02 confere a validação antecipada, com a mensagem Carrinho vazio e a orientação para incluir um produto.

### 4.2.12 TS12 Unidade ou canal inválido

**Entrada:** unidade XYZ e, em outra tentativa, canal SMS. **Esperado:** UNIDADE_INVALIDA e CANAL_INVALIDO, respectivamente, com HTTP 422. **Obtido:** aprovado, EV01. Mesmo que a interface ofereça apenas opções válidas, o serviço precisa conferir os valores recebidos diretamente.

### 4.2.13 TS13 Produto indevido

**Entrada:** identificador de produto contendo texto de tentativa de injeção SQL. **Esperado:** PRODUTO_INVALIDO, HTTP 422, tabela de pedidos existente e nenhum pedido criado. **Obtido:** aprovado, EV01. O resultado comprova a rejeição dessa entrada hostil específica. A avaliação de outras técnicas de ataque exige testes adicionais.

### 4.2.14 TS14 Persistência e repetição

**Passos:** confirmar o pedido via HTTP, criar uma nova instância do serviço com o mesmo banco e reenviar o pedido. **Esperado:** mesmo ID e indicação de repetição. **Obtido:** aprovado, EV01. O cenário verifica se o serviço recriado reconhece o registro no banco. Queda de energia durante a gravação e restauração de backup permanecem fora dessa verificação.

### 4.2.15 TS15 Fidelidade entre unidades

**Entrada:** um pedido padrão em Recife e outro em João Pessoa, para a mesma identidade fictícia. **Esperado:** dois pedidos e saldo de 104 pontos. **Obtido:** aprovado, EV01. As chaves podem ter o mesmo valor, pois a unidade também faz parte de sua identificação. Nesse caso, as duas compras são distintas e devem contribuir para o saldo comum de fidelidade.

### 4.2.16 TS16 Resposta inesperada da integração

**Passos:** substituir o gateway simulado por um que retorne estado inválido e enviar o pedido. **Esperado:** GATEWAY_INVALIDO, HTTP 502, nenhum pedido e estoque integralmente preservado. **Obtido:** aprovado, EV01. A resposta inválida provoca uma falha controlada na integração e permite conferir se a transação é desfeita por completo.

### 4.2.17 TS17 Eventos e TS18 pedido inexistente

TS17 cria um pedido em cada estado e espera três eventos, cada um com os cinco campos definidos em RQ06. TS18 consulta diretamente a regra de aplicação com um ID inexistente e espera o erro NAO_ENCONTRADO, com código 404. **Obtido:** ambos aprovados, EV01. Os eventos registram os campos previstos para acompanhar o pedido, sem armazenar o corpo da requisição, nome ou documento pessoal.

### 4.2.18 PR01 a PR12 Resolução de pendências

PR01 aprova o pedido padrão pendente, repete a decisão e consulta o resultado. Espera-se o mesmo pedido, R$ 52,20, 52 pontos, baixa única e dois eventos: criação e confirmação. PR02 repete a recusa e exige estoque e pontos preservados. PR03 tenta inverter uma decisão já concluída e espera PAGAMENTO_JA_CONFERIDO, com código 409.

PR04 envia vinte aprovações concorrentes para a mesma pendência. Somente uma pode aplicar os efeitos. PR05 envia uma aprovação e uma recusa ao mesmo tempo e exige um único estado final. PR06 disputa as últimas dez unidades entre dois pedidos pendentes: um confirma e o outro recebe SEM_ESTOQUE. PR07 esgota um item depois da criação da pendência e confere a ausência de baixa parcial, a manutenção do estado PENDENTE e a possibilidade de recusar depois.

PR08 impede a resolução por outro proprietário e verifica pedido inexistente. PR09 aceita apenas uma decisão prevista e rejeita campos indevidos. PR10 atualiza um banco de versão anterior preservando os registros. Uma pendência antiga sem os itens salvos pode ser recusada, mas sua aprovação é bloqueada. PR11 reinicia o serviço e confirma uma pendência de João Pessoa sem fidelidade, preservando o estoque de Recife e mantendo zero pontos.

PR12 provoca uma falha ao registrar o evento de confirmação. O pedido deve continuar pendente, com estoque e pontos inalterados. Após remover a falha simulada, uma nova tentativa deve concluir o pedido. Os resultados individuais de PR01 a PR12 são registrados em EV01. Essa sequência verifica a transição no banco local, sem representar falha ou recuperação de uma cobrança real.

## 4.3 Validações complementares e humanas

Concorrência, segurança, carga e recuperação foram verificadas localmente, incluindo o ensaio exploratório. Avaliação com participantes e estresse acadêmico em ambiente dedicado seguem pendentes.

### 4.3.1 Concorrência e segurança

Em CC01, 20 threads repetiram a mesma chave 50 vezes e geraram um único pedido. Em CC02, 50 solicitações com chaves distintas disputaram 10 unidades. Houve 10 confirmações e 40 recusas por falta de estoque. As recusas são o resultado esperado quando acaba o produto.

SE01 verifica a tentativa de consulta por outro cliente, e SE02, por operador de outra unidade. Os testes da API incluem ausência de sessão, JSON inválido, campos pessoais indevidos, corpo maior que 16 KB e cabeçalhos de resposta. A autorização do operador foi avaliada na camada de aplicação, pois o protótipo não possui tela de login de funcionário.

API07 verifica o contrato de resolução simulada: sessão obrigatória, acesso pelo proprietário, corpo válido e retorno HTTP 200 com indicação de repetição. API08 torna o banco ou o arquivo local indisponível durante a requisição e espera uma resposta 503 compreensível, sem detalhes internos. Ao retirar a falha, o serviço deve voltar a responder e permitir a conclusão da pendência. Os registros estão em EV01.

API09 interrompe a conexão durante a resposta, depois de o pedido ser gravado. O serviço deve encerrar o envio sem tentar uma segunda resposta. Ao repetir a solicitação com a mesma chave, o teste exige a recuperação do pedido original, sem outra baixa de estoque, crédito de pontos ou evento. API10 envia um JSON válido com menos bytes que o tamanho declarado em Content-Length. O serviço deve rejeitar esse corpo incompleto com HTTP 400 e código JSON_INVALIDO, sem criar pedido. Os dois casos integram a revisão 0.5 e estão registrados em EV01.

### 4.3.2 UAT01 Protocolo de aceitação e usabilidade

**Situação.** Piloto e UAT01 completo pendentes. O protocolo prevê dez adultos com perfis de cliente e operação. Após a orientação sobre a sessão e os dados fictícios, cada participante deverá selecionar a unidade, montar o pedido, aplicar o cupom, conferir o total e interpretar a confirmação ou a pendência.

A ficha de cada sessão deve registrar código anônimo, canal, dispositivo, duração, ajuda recebida, dificuldades e satisfação de 1 a 5. A meta é de pelo menos nove conclusões sem intervenção em até 120 segundos e 85% de notas 4 ou 5 entre as respostas válidas. A amostra de dez pessoas serve para explorar dificuldades no fluxo.

**Aceite de negócio:** um representante da operação deverá conferir os valores, a regra de fidelidade, o estoque por unidade e o encaminhamento da pendência. Nome, data e aprovação serão registrados somente após a participação efetiva. A retirada e a limpeza de sessão do totem precisam de um protótipo complementar para serem avaliadas.

### 4.3.3 Estresse e recuperação

**Procedimento acadêmico.** Planejado / Não executado. Em ambiente dedicado, estão previstas etapas de 10, 20 e 50 clientes concorrentes por cinco minutos cada, seguidas de cinco minutos de observação da recuperação. A coleta incluirá p95, erros técnicos, bloqueios e uso de recursos. Se os limites forem ultrapassados ou houver saturação, a etapa deverá ser encerrada e a carga reduzida.

**Verificações locais executadas.** EV02 confirmou 200 pedidos com 10 threads (média de 61,121 ms e p95 de 149,676 ms). Em CC02, cinquenta pedidos disputaram dez unidades de estoque, com dez confirmações e quarenta rejeições esperadas.

**Ensaio exploratório de 26/11/2026.** Com apoio do Codex, a API local passou pela mesma sequência de carga e recuperação, com pagamento simulado e gerador e servidor no mesmo processo. As três etapas somaram 23.691 pedidos bem-sucedidos. A recuperação teve 60 checagens e um novo pedido confirmado. O registro consta na Planilha de Métricas e em Diagnostico_Tecnico_IA/resumo.json.

### 4.3.4 Recuperação e conclusão pela interface

Na revisão 0.4, UI09 verifica se o rascunho recuperado conserva unidade, canal, itens, cupom, fidelidade e opção de pagamento. UI10 confere se a confirmação reaparece ao recarregar e se um novo pedido limpa o carrinho. UI11 leva a pendência à aprovação ou recusa simulada e verifica estoque e pontos. Os resultados estão em EV03.

Em UI12, o teste simula a perda da resposta de uma compra, recarrega a página e repete o mesmo conteúdo com a mesma chave. O resultado esperado é recuperar o pedido original sem duplicar seus efeitos. UI15 verifica o limite de oito segundos para uma requisição sem resposta e a repetição segura. Esse limite evita que a tela fique indefinidamente aguardando, mas não comprova que o serviço deixou de processar o pedido. Por isso, uma nova tentativa conserva a solicitação original.

UI13 provoca uma falha na carga inicial do cardápio e outra após a troca de unidade. A compra deve permanecer bloqueada até a atualização bem-sucedida, sem usar o estoque da unidade anterior. UI14 verifica os controles de quantidade nos limites zero, estoque disponível e dez unidades. Esses casos complementam a validação do serviço, pois uma restrição exibida na tela não substitui a conferência no recebimento da API.

UI16 provoca a expiração da sessão local. A tela deve oferecer sua atualização e conservar o conteúdo e a chave da tentativa para concluir a compra após a recarga, com o estoque correto. O caso trata da sessão de demonstração e não avalia autenticação de clientes reais.

UI17 recarrega a página enquanto o envio ainda está em andamento e exige a recuperação do mesmo pedido, sem duplicação. Em UI18, o teste simula a perda da resposta ao resolver uma pendência. A interface deve impedir uma decisão oposta enquanto o resultado estiver incerto e recuperar o estado registrado após a recarga. Esses cenários verificam interrupções em dois momentos diferentes da compra.

# 5 PLANILHA DE MÉTRICAS

O Quadro 12 reúne seis indicadores. A disponibilidade mensal da API e a satisfação seguem como “Não medido”. **Gestão de consentimento.** Pendente (não implementado no protótipo).

Quadro 12 – Indicadores, metas e resultados

| Indicador | Definição e resultado | Meta e decisão |
|---|---|---|
| Defeitos em aberto | 0 defeitos críticos conhecidos em aberto na revisão 0.5. D01 corrigido. | Meta de zero críticos em aberto. Histórico por versão na Tabela 1 (p. 37). |
| Cobertura de testes | RF com ao menos um cenário automatizado / RF do recorte: 8/8 = 100%. | 100% dos oito RF. Ampliar critérios quando o escopo crescer. Não é cobertura de código. |
| Tempo de resposta | Média 61,121 ms, p95 149,676 ms. EV02: 200 pedidos, 10 threads. | Média e p95 abaixo de 2.000 ms. Atende nesta execução local. |
| Disponibilidade mensal da API | RQ02 (EV06). Checagens com API disponível / previstas no mês. Não medido. | Pelo menos 99,5%. Uma checagem por minuto, com lacunas no denominador. |
| Satisfação | Respostas 4 ou 5 / respostas válidas, escala de 1 a 5. Não medido. | Pelo menos 85%. Aplicar pesquisa após a tarefa de UAT. |
| Tempo médio de correção | 0,335 hora entre falha e fechamento original de D01, n=1. Proxy local. | Até 24 h como meta proposta. Não representa histórico operacional. |

Fonte: especificação e registros de verificação do projeto (2026).

## 5.1 Coleta e responsabilidade

A equipe de qualidade reúne testes e defeitos de cada versão. Desenvolvimento revê a latência após mudanças no fluxo. Cabe à operação monitorar a disponibilidade e revisar os dados semanalmente. A satisfação será coletada ao fim de cada sessão de UAT. Resultado abaixo da meta exige ação, responsável e prazo.

O p95 é o 190º dos 200 tempos ordenados, pelo método do posto mais próximo. A média usa as 200 amostras válidas. As cinco requisições de aquecimento ficam fora da coleta. Lacunas de monitoramento permanecem no denominador da disponibilidade.

# 6 RELATÓRIO FINAL DE CONFORMIDADE

O parecer usa os registros de teste para indicar quais requisitos foram atendidos no protótipo, onde ocorreu o D01 e quais avaliações ainda faltam.

## 6.1 Matriz de rastreabilidade

O Quadro 13 liga requisitos de qualidade a testes e evidências. As avaliações que precisam de participantes ou coleta mensal aparecem como pendentes.

Quadro 13 – Rastreabilidade dos requisitos de qualidade

| Requisito | Testes e evidências | Conclusão delimitada |
|---|---|---|
| RQ01 Desempenho | Carga de 200 pedidos (EV02). | Atendido na condição local definida. |
| RQ02 Disponibilidade | Monitoramento mensal (EV06 prevista). | Não medido. |
| RQ03 Segurança | SE01, SE02, API02, API04 (EV01). | Casos definidos aprovados. Autenticação real pendente. |
| RQ04 Usabilidade | UI05, UI06 (EV03). UAT01 (EV05 prevista). | Layout verificado. Avaliação com usuários pendente. |
| RQ05 Confiabilidade | TS02 a TS07, TS15, TS16, CC01, API09, API10, PR01 a PR12 (EV01). UI09 a UI12, UI15 a UI18 (EV03). | Consistência local, rejeição de corpo incompleto, resolução simulada e retomada na mesma aba. |
| RQ06 Observação | TS04, TS17, PR01 a PR07, PR12 (EV01). | Um evento de criação e um por transição efetiva, sem duplicação nos reenvios. |
| RQ07 Concorrência | CC01 e CC02 (EV01). | Atendido com 50 tentativas e 20 threads. |
| RQ08 Testabilidade | TU, TS, API e UI (EV01, EV03, EV04). | Oito RF com casos automatizados, sem medição de linhas. |

Fonte: especificação e registros de verificação do projeto (2026).

### 6.1.1 Cobertura funcional utilizada no indicador

O cálculo de cobertura considera a presença de pelo menos um cenário automatizado para cada requisito funcional. O Quadro 14 mostra quais casos sustentam essa contagem.

Quadro 14 – Cobertura dos requisitos funcionais

| RF | Casos que demonstram sua cobertura |
|---|---|
| RF01 | TS01, TS07, TS12, API06. |
| RF02 | TU03, TU04, TS06, TS10, TS11, TS13. |
| RF03 | TU01, TU02, TS09, UI01, UI02. |
| RF04 | TS02, TS03, TS16, PR01 a PR03, PR05, PR07, PR09 a PR11, UI01, UI03, UI04, UI11. |
| RF05 | TS02, TS03, TS06, TS07, CC02, PR01, PR02, PR04 a PR07, PR11, PR12, UI11, UI14. |
| RF06 | TU01, TU02, TS04, TS08, TS15, PR01, PR02, PR04 a PR07, PR11, PR12, UI11. |
| RF07 | TS03, TS04, TS05, TS14, CC01, API01, API09, PR01 a PR05, UI09, UI10, UI12, UI15 a UI18. |
| RF08 | SE01, SE02, TS18, API01, API02, API07, PR08. |

Fonte: especificação e registros de verificação do projeto (2026).

Os oito requisitos funcionais têm pelo menos um caso automatizado. EV05 descreve o teste com participantes, enquanto EV06 define a coleta mensal da disponibilidade da API. Ambos são protocolos com execução pendente.

## 6.2 Resultados e parecer

O parecer considera os testes, o comportamento sob carga e o tratamento das falhas, dentro da versão e das condições registradas nas evidências.

### 6.2.1 Execução final

Em 28 de setembro de 2026, a revisão 0.5 passou em **54/54 testes em Python e 18/18 cenários no navegador**. EV01 reúne os casos Python e EV03 traz os da interface. A suíte Python cobre unidades, sistema, segurança, concorrência, API, regressão e pendências. Na contagem, um método vale um teste, mesmo quando usa várias entradas.

Durante a carga, foram confirmados 200 de 200 pedidos. O maior tempo de resposta foi de 1108,249 ms. A vazão média foi de 151,27 pedidos por segundo em uma janela de 1,322 segundos. A base estava nova e o pagamento era simulado, sem latência externa. Por isso, os valores servem para comparar execuções locais nas mesmas condições. Estimar a capacidade de atendimento da rede exigiria uma carga mais longa, infraestrutura de produção e comunicação com serviços externos.

### 6.2.2 Defeito D01 e regressão

Na primeira rodada, a transação do SQLite terminava ao sair do gerenciador de contexto, mas a conexão permanecia aberta. O Windows mantinha os arquivos em uso, o que impedia a exclusão dos bancos temporários mesmo quando a regra do pedido produzia o resultado esperado.

Os 26 erros de encerramento em 34 testes tinham uma única causa, registrada como D01. A correção passou a fechar a conexão na saída do contexto, inclusive quando ocorre uma exceção. O erro não voltou no reteste.

EV07 guarda o registro inicial e o fechamento do D01 em 0,335 h. EV01 mostra o resultado do reteste. O intervalo mede a correção original e exclui as alterações das revisões seguintes.

### 6.2.3 Correções de execução

As revisões também passaram a incluir testes de falha. RG01 exige resposta 401 para um cabeçalho de sessão não ASCII. RG02 confere se o coletor registra falhas em subtestes e na limpeza dos recursos, enquanto RG03 exige que uma carga com falha termine com indicação de erro. RG04 verifica a recusa de uma segunda instância na mesma porta.

UI07 confere o bloqueio de mudanças durante o envio. Em UI08, a resposta se perde e o pedido é reenviado com o mesmo conteúdo e chave, sem nova baixa. UI01 registra outra correção: se a atualização do cardápio falha após a compra, a confirmação continua visível com o aviso sobre o estoque. EV08 reúne os ajustes e suas verificações.

A revisão 0.4 amplia a recuperação: o rascunho, o resultado e a solicitação ainda sem resposta permanecem disponíveis após recarregar a mesma aba. O carregamento do cardápio pode ser repetido, e uma requisição sem resposta deixa de bloquear a tela após oito segundos. A conclusão simulada de pendências permite observar a confirmação ou a recusa mantendo o pedido original. Os cenários PR01 a PR12, API07, API08 e UI09 a UI18 verificam esses comportamentos e seus efeitos nos registros.

A revisão 0.5 corrigiu duas falhas nas requisições. Uma desconexão depois da gravação podia levar o servidor a tentar responder novamente com erro 503. Também era possível aceitar um corpo menor que o tamanho declarado, caso o trecho recebido ainda formasse um JSON válido. O envio agora termina quando a conexão é interrompida, e o comprimento do corpo é conferido antes de processar o pedido. API09 e API10 verificam essas correções. A organização das transações em uma função comum mantém o fechamento da conexão e a confirmação ou reversão conjunta dos efeitos sobre pedido, estoque e pontos.

### 6.2.4 Parecer

O protótipo está apto à demonstração local. Os testes confirmaram os cálculos e as mudanças de estado previstas, inclusive com falhas de pagamento, consulta indevida e reenvio de uma solicitação.

Faltam o piloto, o UAT01 completo, os testes em aparelhos físicos e o estresse acadêmico em ambiente dedicado (seção 4.3.3). Para uso comercial, ainda é preciso medir a disponibilidade mensal, autenticar clientes reais, conciliar pagamentos com o provedor e implantar os controles de proteção de dados. A pendência é resolvida com pagamento simulado.

Tabela 1 – Defeitos por versão

| Ciclo | Registro de defeitos e verificação |
|---|---|
| Execução inicial (EV07) | 1 defeito confirmado (D01). Conexões SQLite permaneceram abertas no Windows. Houve 26 erros de execução em 34 testes. A correção original levou 0,335 h. |
| Revisão 0.4 | Ajustes de recuperação e interface. Total de defeitos registrados não apurado. |
| Revisão 0.5 | Correções de desconexão e Content-Length. Sem reincidência registrada de D01 (54 testes em Python e 18 no navegador aprovados). Zero críticos conhecidos em aberto. Total de defeitos registrados não apurado. |

Dados de EV01, EV03, EV07 e EV08.

**Amostra da página pública.** Em 26/11/2026, 16 de 16 checagens (100%) passaram em 15 minutos, com apoio do Codex (janela_pagina_publica.csv). A disponibilidade mensal da API segue como “Não medido” em RQ02 (EV06).

**Gestão de consentimento.** Pendente (não implementado no protótipo). Foram verificados o aviso de uso de dados fictícios e a fidelidade opcional desmarcada. Ver controles da seção 3.3.1.

## 6.3 Evidências da interface em computador

A Figura 2 mostra a página do restaurante no computador, com o cardápio ao lado do resumo do pedido.

Figura 2 – Tela do restaurante em computador

![Tela do restaurante, com cardápio e resumo do pedido](4992220_Projeto_Qualidade_Completo/Projeto_Qualidade_4992220/evidencias/tela_desktop.png)

Fonte: captura do protótipo durante a verificação da interface (2026).

Os tons de areia, barro e verde, as serifas e as ilustrações inspiradas em xilogravura remetem à cozinha nordestina. O cardápio, o cupom e o total ficam visíveis no fluxo de compra testado por UI01. A captura integra EV03.

A tela de confirmação mostra o valor da compra e os pontos concedidos (Figura 3).

Figura 3 – Confirmação do pedido e crédito de fidelidade

![Confirmação do pedido](4992220_Projeto_Qualidade_Completo/Projeto_Qualidade_4992220/evidencias/detalhe_confirmacao.png)

Fonte: registro do teste UI01 na API local (2026).

No UI01, a API local confirmou R$ 52,20 e 52 pontos com um código de pedido gerado na execução. O pagamento foi simulado, sem cobrança ou comunicação com um provedor.

## 6.4 Evidências da interface móvel e privacidade

Na largura de 390 pixels, o resumo reúne itens, desconto e total antes da confirmação do pedido (Figura 4).

Figura 4 – Resumo do pedido na interface móvel

![Resumo móvel](4992220_Projeto_Qualidade_Completo/Projeto_Qualidade_4992220/evidencias/resumo_mobile.png)

Fonte: captura do protótipo no navegador (2026).

A verificação UI05 incluiu também as larguras de 360 e 768 pixels. Nos tamanhos avaliados, não houve rolagem horizontal, e os controles de quantidade atenderam à dimensão mínima definida. A avaliação foi feita no navegador redimensionado. O teste em aparelhos físicos continua previsto.

O aviso de privacidade pode ser consultado na própria tela de pedido. A Figura 5 registra sua abertura durante UI06.

Figura 5 – Aviso de privacidade

![Aviso de privacidade](4992220_Projeto_Qualidade_Completo/Projeto_Qualidade_4992220/evidencias/aviso_privacidade.png)

Fonte: registro do teste UI06 no navegador (2026).

O aviso explica a finalidade do armazenamento local e da recuperação na mesma aba. Também informa que os dados são fictícios e que nenhum dado de cartão é solicitado. A opção de fidelidade começa desmarcada. Quem usa a demonstração escolhe se quer participar.

O material de apoio inclui as capturas de pagamento recusado e pendente. As imagens permitem conferir as mensagens exibidas. Os registros dos testes e as consultas ao banco mostram se o pedido, o estoque e os pontos ficaram no estado esperado.

## 6.5 Catálogo e reprodução das evidências

O Quadro 15 localiza os registros EV01 a EV04, EV07 e EV08. Os protocolos EV05 e EV06 ainda aguardam coleta.

Quadro 15 – Catálogo das evidências

| ID | Conteúdo e localização no pacote |
|---|---|
| EV01 | evidencias/testes.json e testes.txt: resultados individuais, ambiente e instante UTC. |
| EV02 | evidencias/desempenho.json: 200 amostras, média, p95, máximo e condições da carga. |
| EV03 | evidencias/interface.json e capturas PNG: 18 cenários no navegador, com banco temporário. |
| EV04 | evidencias/fontes_sha256.json: impressão digital dos arquivos Python e HTML da execução de 28/09/2026, preservada como registro histórico. |
| EV05 | Protocolo UAT01 deste relatório. Resultado ainda não coletado. |
| EV06 | Protocolo de disponibilidade RQ02. Resultado ainda não coletado. |
| EV07 | evidencias/execucao_inicial.json, execucao_inicial.txt e defeito.json: falha D01 e seu fechamento original. Caminhos locais abreviados no registro textual. |
| EV08 | evidencias/correcoes_execucao.json: ajustes de execução e testes de regressão associados. |

Fonte: especificação e registros de verificação do projeto (2026).

Os hashes de EV04 identificam os arquivos usados em 28 de setembro. A consolidação de outubro inclui ajustes posteriores, como reutilizar uma demonstração que já ocupa a porta local. As medições do relatório continuam vinculadas a EV01, EV02 e EV03, com o ambiente e a versão de cada execução.

[Arquivos de evidência no GitHub](https://github.com/dmfariaas/Projeto-final/tree/main/4992220_Projeto_Qualidade_Completo/Projeto_Qualidade_4992220/evidencias)

### 6.5.1 Reprodução local

Para usar a demonstração local, é necessário Python 3.11 ou superior. O pacote inclui o protótipo e o guia de execução, sem exigir conta externa nem dados bancários.

1. Na pasta `prototipo`, abra um terminal.
2. Execute `python api.py` e acesse `http://127.0.0.1:8765`.
3. Para verificar as regras e a API, execute `python run_evidence.py`.
4. Confira em `evidencias` a versão e os resultados antes de atualizar o relatório.

Os testes de interface usam Node.js, Playwright e Chrome. O guia explica como executar `qa_interface.mjs`, que cria um servidor e um banco temporários.

Para zerar os dados da demonstração local, pare o servidor e remova `demo.sqlite3`. Os testes usam bancos separados.

# 7 CONCLUSÃO

No cenário de referência, a aplicação do cupom levou o total a R$ 52,20. Ao confirmar o pedido, o serviço atualizou o estoque da unidade e creditou os 52 pontos uma única vez quando a fidelidade estava ativa. Nos testes em que a resposta se perdeu, o reenvio com a mesma chave recuperou o pedido existente e preservou os saldos.

A execução inicial também evidenciou uma falha no encerramento dos testes. Conexões SQLite permaneceram abertas no Windows e impediram a remoção dos bancos temporários. O defeito D01 reuniu as 26 ocorrências, e o reteste de regressão confirmou a correção.

Os resultados sustentam a demonstração local com pagamento simulado. O piloto e o UAT01 completo, os testes em aparelhos físicos, o estresse em ambiente dedicado e a medição mensal da API permanecem pendentes. Para uso comercial, o Quadro 16 também prevê autenticação real, conciliação de pagamentos e controles de proteção de dados.

Quadro 16 – Próximas ações e evidências de conclusão

| Prioridade | Próxima ação | Evidência de conclusão |
|---|---|---|
| Antes da entrega | Revisar a consistência do documento e repetir os fluxos principais da aplicação. | Registro das alterações e nova execução conferida. |
| Antes da entrega | Conferir os cinco componentes no PDF único e o nome 4992220_Projeto_Qualidade.PDF. | Documento legível, identificação completa e arquivo nomeado conforme o roteiro. |
| Próxima validação | Executar UAT01 e testar dispositivos físicos. | Fichas anônimas, tempos, dificuldades e pesquisa. |
| Antes de produção | Implantar identidade real, autorização completa, retenção e atendimento de direitos. | Revisão técnica e de privacidade com responsáveis. |
| Antes de produção | Integrar a conciliação ao provedor, implementar reserva distribuída e recuperação além da sessão da aba. | Testes de falha distribuída, autenticação e recuperação entre sessões. |
| Antes de produção | Testar sob estresse e acompanhar a disponibilidade mensal. | Relatórios de carga prolongada e monitoramento. |

Fonte: planejamento do projeto (2026).

# REFERÊNCIAS

BRASIL. **Lei nº 13.709, de 14 de agosto de 2018**. Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, DF: Presidência da República, 2018. Texto compilado. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm. Acesso em: 15 set. 2026.

ISO. **ISO/IEC 25010:2023**: systems and software engineering: systems and software Quality Requirements and Evaluation (SQuaRE): product quality model. 2. ed. Geneva: ISO, 2023. Página pública da norma. Disponível em: https://www.iso.org/standard/78176.html. Acesso em: 15 set. 2026.

ISTQB. **Certified Tester Foundation Level syllabus**. Version 4.0.1. [S. l.]: ISTQB, 2024. Disponível em: https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf. Acesso em: 15 set. 2026.

NASCIMENTO, Rodrigo. **Projeto multidisciplinar: trilha Qualidade de Software: rede Raízes do Nordeste**. [S. l.]: UNINTER, 2026. 18 p. Roteiro de atividade prática, arquivo identificado como revisão 0.3.

# DECLARAÇÃO DE USO DE INTELIGÊNCIA ARTIFICIAL

**Ferramentas e finalidade.** ChatGPT e Codex, da OpenAI, apoiaram a redação, a especificação dos requisitos e o planejamento dos testes. Também auxiliaram na implementação e na revisão do protótipo, na organização das métricas e na publicação. Na preparação do PDF, o Codex apoiou a revisão do tom acadêmico, a conferência das evidências e a diagramação.

**Prompts principais.** Os itens abaixo sintetizam pedidos registrados na conversa e preservam seu sentido.

1. Atue como um revisor acadêmico e analista de projetos. Analise minuciosamente o roteiro fornecido abaixo e extraia:
   1. Requisitos obrigatórios: O que precisa ser feito ou desenvolvido.
   2. Entregáveis esperados: Formatos, arquivos e prazos exigidos.
   3. Critérios de avaliação: O que terá maior peso na nota e como evitar penalizações.

   Apresente o resultado em tópicos estruturados e destaque qualquer ambiguidade ou ponto crítico de atenção.
2. Atue como um especialista em normalização documental (ABNT). Ajuste a estrutura e a formatação do texto abaixo seguindo rigorosamente as normas ABNT vigentes (como NBR 14724 para trabalhos acadêmicos e NBR 6023 para referências), aplicando apenas as regras pertinentes ao escopo do roteiro fornecido.

   Indique explicitamente o que foi alterado (margens, espaçamento, citações, referências, numeração de seções) e devolva o texto pronto para uso.
3. Atue como um editor e revisor de textos profissional. Revise o conteúdo abaixo corrigindo erros de ortografia, gramática, pontuação e concordância. Aprimore a fluidez, a coesão e a coerência argumentativa para que a linguagem soe clara, natural e adequada ao público-alvo, sem alterar o sentido original das ideias.
4. Atue como um engenheiro de QA (Garantia de Qualidade) e desenvolvedor sênior. Analise os fluxos operacionais e lógicos deste sistema de restaurante (ex.: pedidos, mesas, cozinha, estoque, pagamentos). Identifique gargalos, bugs, falhas de estado ou casos de borda não tratados.

   Para cada falha encontrada:

   1. Descreva o problema e o impacto no fluxo.
   2. Apresente o código ou a lógica corrigida.
5. Atue como um engenheiro de software DevOps. Faça uma revisão final na estrutura deste projeto antes do deploy/commit: verifique arquivos temporários desnecessários, dependências, .gitignore, exposição de chaves sensíveis e clareza do README.md.

   Em seguida, forneça a sequência exata de comandos Git (status, add, commit seguindo Conventional Commits e push) para subir todas as alterações pendentes ao repositório no GitHub de forma segura.

**Trechos aproveitados.** ChatGPT e Codex apoiaram o Resumo, o Abstract e as seções 1 a 7. Os exemplos abaixo mostram trechos da versão revisada.

1. Resumo: “A finalização de pedidos em aplicativo, web, totem, balcão e retirada exige que o valor confirmado, o estoque e os pontos de fidelidade permaneçam consistentes quando o pagamento fica sem resposta ou a solicitação é reenviada.”
2. Introdução: “No cenário de dois baiões e um suco, o cupom RAIZES10 reduz o total para R$ 52,20.”
3. Conclusão: “No cenário de referência, a aplicação do cupom levou o total a R$ 52,20.”

No código, o apoio abrangeu interface, serviço de pedidos, armazenamento, testes automatizados, iniciadores e guias. Os resultados de execução estão vinculados aos registros do projeto.

O Codex auxiliou na execução do ensaio exploratório local de 26/11/2026 e na conferência dos registros de carga, estresse e recuperação na Planilha de Métricas e nas seções 4.3, 5 e 6 do relatório.
