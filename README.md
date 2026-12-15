<p align="center">
  <img src="logo.png" alt="RecebAI, plataforma de recebimento inteligente" width="420">
</p>

# RecebAI

Um jeito simples de avisar o morador que a encomenda dele chegou, pensado para comunidades que não têm CEP.

O RecebAI foi o Projeto Integrador da disciplina de Introdução à IA, na PUC-Rio, feito em equipe. A proposta da disciplina era encontrar um problema real, que afetasse a sociedade de forma positiva em algum ambiente, e resolvê-lo com uma plataforma low-code (n8n) e IA generativa. Este repositório é a minha cópia do projeto original, que está em https://github.com/Bripper07/recebai.

Painel publicado pelo grupo: https://bripper07.github.io/recebai/. Ele conversa com o n8n do grupo, então, se essa instância estiver desligada, as telas abrem sem dados.

---

## Sumário

- [O ponto de partida](#o-ponto-de-partida)
- [O problema que encontramos](#o-problema-que-encontramos)
- [A solução](#a-solução)
- [Veja funcionando](#veja-funcionando)
- [Testado de verdade](#testado-de-verdade)
- [Como funciona por dentro](#como-funciona-por-dentro)
- [Decisões e obstáculos](#decisões-e-obstáculos)
- [Funcionalidades](#funcionalidades)
- [Resultados](#resultados)
- [Próximos passos](#próximos-passos)
- [Minha participação](#minha-participação)
- [Equipe e créditos](#equipe-e-créditos)
- [Como rodar a interface](#como-rodar-a-interface)
- [Dados pessoais](#dados-pessoais)

---

## O ponto de partida

A disciplina colocou duas condições. A primeira era usar uma plataforma low-code, que é uma ferramenta em que a lógica de um sistema é montada ligando blocos prontos, com pouco código escrito à mão. Nós usamos o n8n. A segunda era usar IA generativa, que são modelos, como o GPT, capazes de escrever textos a partir de uma instrução. Além disso, o projeto precisava fazer bem a alguma parte da sociedade.

Por isso o grupo começou pelo problema e deixou a ferramenta para depois. Olhamos para o que acontecia perto de nós.

## O problema que encontramos

Alguns integrantes do grupo vivem em comunidades como a Rocinha e o Parque da Cidade. Olhando para o que eles viam no dia a dia, percebemos que boa parte dessas comunidades não tem CEP. O CEP é o código postal que as transportadoras usam para localizar um endereço, e sem ele a entrega na porta de casa não acontece.

O que existe no lugar é um ponto de recebimento, tocado por uma associação de moradores ou por um pequeno centro local, que recebe as encomendas de todo mundo de uma vez. Nos pontos que conhecemos, o controle era todo manual, feito no papel. Isso traz consequências bem concretas:

- encomendas se perdem ou chegam violadas;
- o morador não sabe quando o pacote chegou e precisa ir até o balcão perguntar;
- quem atende perde tempo procurando o pacote no meio dos outros;
- encomendas esquecidas se acumulam no espaço.

Havia ainda um segundo ponto: boa parte dos moradores tem pouca familiaridade com tecnologia. Uma solução que exigisse instalar um aplicativo novo ou entender uma tela complicada ia ficar de fora justamente para quem mais precisa dela.

## A solução

O RecebAI cuida do último trecho do caminho de uma encomenda, do momento em que ela chega ao ponto de recebimento até o morador retirá-la. A entrega em si continua com a transportadora.

Quem trabalha no ponto de recebimento usa um painel web simples, com poucos campos. Quando registra uma encomenda, o sistema procura o morador no cadastro, escreve uma mensagem para ele com ajuda de uma IA e a envia pelo WhatsApp, que já está no celular de todo mundo. Se o pacote ficar parado por três dias, um novo aviso sai sozinho. O morador também pode conversar com um assistente no próprio WhatsApp para perguntar se chegou alguma coisa em seu nome. E quem administra o local recebe um relatório com os números da operação, escrito pela IA e enviado por e-mail.

O princípio que guiou o desenho foi a simplicidade, tanto para quem administra quanto para quem recebe. O morador não instala nada, não decora código de rastreio e conversa em linguagem comum.

---

## Veja funcionando

Os vídeos abaixo foram gravados para este portfólio. Eles usam o painel real do projeto com dados inventados e uma API simulada. As telas de celular são ilustrações, e as respostas do assistente foram roteirizadas para a gravação. Clique na miniatura para abrir o vídeo.

### 1. Da portaria ao aviso no celular

<a href="docs/videos/01-da-portaria-ao-aviso.mp4"><img src="docs/videos/miniaturas/01.jpg" alt="Miniatura do vídeo 1: registro de uma encomenda no painel e a mensagem de aviso no celular do morador" width="560"></a>

Vídeo 1 (1:31). Quem trabalha no ponto de recebimento registra uma encomenda, o nome do morador vem do cadastro e o aviso chega ao celular dele.

### 2. Perguntando ao assistente pelo celular

<a href="docs/videos/02-assistente-no-celular.mp4"><img src="docs/videos/miniaturas/02.jpg" alt="Miniatura do vídeo 2: conversa do morador com o assistente de encomendas" width="560"></a>

Vídeo 2 (0:53). O morador pergunta o que chegou e faz uma pergunta de acompanhamento. O assistente responde com os dados da planilha e lembra do que foi dito antes na conversa.

### 3. Entregando a encomenda e cadastrando moradores

<a href="docs/videos/03-retirada-e-moradores.mp4"><img src="docs/videos/miniaturas/03.jpg" alt="Miniatura do vídeo 3: baixa de uma retirada e cadastro de um novo morador no painel" width="560"></a>

Vídeo 3 (1:32). A retirada fica registrada com o nome de quem levou, o histórico e os números do painel se atualizam e um novo morador entra no cadastro.

### 4. O olhar do gestor: relatório e encomendas paradas

<a href="docs/videos/04-relatorio-do-gestor.mp4"><img src="docs/videos/miniaturas/04.jpg" alt="Miniatura do vídeo 4: relatório do gestor com as encomendas paradas e o lembrete ao morador" width="560"></a>

Vídeo 4 (1:19). O relatório da operação, a lista de encomendas esquecidas, o envio por e-mail e o lembrete automático ao morador.

---

## Testado de verdade

O sistema ficou rodando na nuvem e foi testado de ponta a ponta. Em um dos testes, uma pessoa próxima a um dos integrantes recebeu o aviso no WhatsApp e achou que era a entrega de uma encomenda dela de verdade. A mensagem era do RecebAI. Para o grupo, foi um bom sinal de que o texto soava natural.

<p align="center">
  <img src="docs/imagens/mensagens-no-whatsapp.png" alt="Mensagens de aviso de encomenda recebidas no WhatsApp durante os testes" width="720">
</p>

As mensagens acima chegaram no WhatsApp durante os testes. As duas primeiras são da versão inicial, com texto fixo. As três seguintes já foram escritas pela IA e mudam de redação a cada encomenda.

O RecebAI ainda é um protótipo, e ainda não foi colocado em uso diário em uma associação. Para ter uma primeira leitura de valor, o grupo fez demonstrações controladas para pessoas que já lidaram com recebimento de encomendas e para moradores com mais dificuldade com tecnologia. Os operadores viram ganho de agilidade em trocar o papel por uma planilha automática e acharam o reenvio após três dias uma boa ideia contra o acúmulo de caixas. Os moradores destacaram a escolha do WhatsApp: evita viagens perdidas ao balcão e dispensa instalar qualquer aplicativo.

---

## Como funciona por dentro

O painel é um único arquivo `index.html`, a página web do projeto. Ele não guarda nada. Cada ação vira um pedido a um fluxo do n8n, que é uma sequência de blocos ligados entre si, cada um fazendo uma tarefa.

O caminho de uma encomenda nova, do balcão ao celular, é este:

1. Quem atende preenche o formulário do painel (cadastro de morador ou de encomenda).
2. O painel envia os dados a um webhook do n8n. Webhook é um endereço da internet que dispara um fluxo quando recebe um pedido. Dentro do fluxo, um bloco de código JavaScript limpa e padroniza as informações.
3. Um bloco busca, na planilha de moradores, o telefone da pessoa dona da encomenda. A planilha é do Google Sheets e faz o papel de banco de dados, que é o lugar onde as informações ficam guardadas e organizadas. A escolha foi pela simplicidade de manter e pelo custo zero.
4. Um modelo de IA (GPT-4o mini, da OpenAI) escreve a mensagem de aviso com os dados da encomenda.
5. O fluxo grava a encomenda na planilha e responde ao painel.
6. O texto vai para a Evolution API, uma ferramenta externa que se conecta ao WhatsApp e envia a mensagem ao morador. Uma API é uma porta pela qual um programa pede serviços a outro.

O caminho inverso também existe: as mensagens que os moradores mandam no WhatsApp chegam, pela mesma API, a outro fluxo do n8n, que aciona o assistente de IA.

```
Quem atende (painel web) → fluxo do n8n → Google Sheets (acha o telefone do morador)
                                        → modelo de IA (escreve o aviso)
                                        → Google Sheets (grava a encomenda)
                                        → Evolution API → WhatsApp do morador

Morador (WhatsApp) → Evolution API → fluxo do assistente → Google Sheets (consulta as encomendas)
                                                         → modelo de IA com memória da conversa
                                                         → Evolution API → WhatsApp (resposta)

Agendador (todo dia às 9h) → fluxo de lembrete → Google Sheets (encomendas com mais de 3 dias)
                                               → Evolution API → WhatsApp (novo aviso)
```

### Tecnologias

- Interface: HTML, CSS e JavaScript, que são as linguagens com que se monta uma página web. Ela é publicada no GitHub Pages, que hospeda páginas de graça.
- Automação e backend: n8n Cloud, a versão do n8n que roda na nuvem.
- Banco de dados: Google Sheets.
- WhatsApp: Evolution API 2.3.7.
- Inteligência artificial: OpenAI GPT-4o mini, com a Simple Memory do n8n, que guarda as últimas mensagens da conversa para o assistente lembrar do contexto.
- E-mail: Gmail ligado ao n8n por OAuth2, um jeito de autorizar o n8n a usar a conta sem entregar a senha.

### Os fluxos do n8n

Ao todo são 10 fluxos. Os quatro que mais dizem sobre o projeto estão aqui, e os demais ficam logo abaixo.

#### Registrar encomenda e notificar

Recebe os dados do painel, trata as informações, procura o morador na planilha, pede à IA o texto do aviso, grava a linha e responde ao painel. Depois envia a mensagem pelo WhatsApp.

<img src="docs/imagens/fluxos/03-registrar-encomenda.jpg" alt="Fluxo do n8n que registra a encomenda e envia a notificação" width="900">

#### Agente conversacional

O morador escreve no WhatsApp, o fluxo lê a planilha e entrega os dados a um agente de IA com memória simples da conversa. O agente responde em linguagem natural, e a resposta volta ao WhatsApp.

<img src="docs/imagens/fluxos/08-agente-conversacional.jpg" alt="Fluxo do n8n do agente conversacional, com modelo da OpenAI e memória simples" width="900">

#### Relatório por e-mail

Quando o gestor pede, o fluxo entrega os números da operação a um modelo de IA, que redige um e-mail formal, e o Gmail o envia.

<img src="docs/imagens/fluxos/10-relatorio-por-email.jpg" alt="Fluxo do n8n que gera o relatório com IA e envia por e-mail" width="900">

#### Reenvio de notificação

Todo dia às 9h, um agendador lê a planilha, separa as encomendas paradas há mais de 3 dias e reenvia o aviso aos moradores.

<img src="docs/imagens/fluxos/09-reenvio-de-notificacao.jpg" alt="Fluxo do n8n que reenvia a notificação das encomendas paradas" width="900">

<details>
<summary>Os outros cinco fluxos</summary>

<br>

Nos nomes abaixo, GET é um pedido para ler informações e POST é um pedido para enviar informações.

Listar encomendas, `GET /recebai/encomendas`: lê a planilha e devolve as encomendas, com filtro por status.

<img src="docs/imagens/fluxos/02-listar-encomendas.jpg" alt="Fluxo do n8n que lista as encomendas" width="700">

Confirmar retirada, `POST /recebai/encomendas/retirar`: encontra a linha da encomenda e troca o status para retirado, com data, hora e o nome de quem levou.

<img src="docs/imagens/fluxos/04-confirmar-retirada.jpg" alt="Fluxo do n8n que confirma a retirada" width="700">

Estatísticas, `GET /recebai/stats`: calcula os totais que alimentam o dashboard e o relatório.

<img src="docs/imagens/fluxos/05-estatisticas.jpg" alt="Fluxo do n8n que calcula as estatísticas" width="700">

Cadastro de moradores, `POST /recebai/moradores`: padroniza os dados e grava o morador na planilha.

<img src="docs/imagens/fluxos/06-cadastro-de-moradores.jpg" alt="Fluxo do n8n que cadastra moradores" width="700">

Listar moradores, `GET /recebai/moradores`: devolve o cadastro, usado para preencher o nome a partir da unidade.

<img src="docs/imagens/fluxos/07-listar-moradores.jpg" alt="Fluxo do n8n que lista os moradores" width="700">

O fluxo 1, que servia o HTML do painel, foi desativado quando a interface passou para o GitHub Pages.

</details>

A pasta `workflows` guarda a exportação dos fluxos 1 a 7 feita durante o desenvolvimento. A versão final do fluxo 3, com a IA escrevendo o aviso, é a da imagem acima.

---

## Decisões e obstáculos

O grupo trabalhou sem financiamento, em paralelo com as provas e entregas da faculdade. Boa parte das decisões de engenharia veio dessas limitações.

- Trocamos a IA na entrada de dados por formulários. A ideia inicial era usar agentes de IA para organizar dados brutos na entrada e OCR (tecnologia que lê texto em uma imagem) para cadastrar pacotes a partir da foto da etiqueta. Nos testes, as duas coisas se mostraram lentas, caras e pouco práticas para quem atende no balcão. Ficamos com formulários estruturados e blocos de código em JavaScript dentro do n8n, que são mais baratos e respondem mais rápido.
- O custo da IA pesou. Cada texto que o modelo lê ou escreve é cobrado por token, que é um pedacinho de texto. Como o projeto não tinha verba, manter os tokens da OpenAI foi um dos maiores obstáculos. Hoje a IA aparece em três lugares: no aviso, no assistente e no relatório.
- O n8n Cloud gratuito dura 14 dias. Para manter o desenvolvimento andando, o grupo precisou administrar várias contas de teste.
- O n8n não tem integração gratuita com o WhatsApp. Pesquisamos e homologamos a Evolution API, que resolveu a comunicação com boa estabilidade.
- Usamos ferramentas generativas, como o Codex e o Claude, de apoio para trechos de código mais difíceis e para o layout, sempre com revisão do grupo e só aceitando o que a equipe entendia.

### Evolução da identidade visual

À esquerda, a primeira versão do painel (a faixa vermelha é um erro de conexão da captura de tela). À direita, a versão final, com o logotipo e as cores do RecebAI.

<img src="docs/imagens/evolucao-do-painel.jpg" alt="Primeira versão do painel à esquerda e versão final à direita" width="900">

---

## Funcionalidades

Painel de quem atende:

- Cadastro de moradores, com nome, celular com DDD, unidade e CPF opcional.
- Cadastro de encomendas, com destinatário, código de rastreio e transportadora. O nome do morador vem preenchido a partir da unidade.
- Baixa de retirada com o nome de quem levou, a data e a hora.
- Lista de encomendas com busca em tempo real e histórico das retiradas, para achar um pacote quando o morador chega ao balcão.
- Dashboard, que é a tela de resumo, com o volume de entregas, os pacotes pendentes e as retiradas do dia.
- Relatório do gestor, com gráficos por transportadora e por unidade, lista de encomendas paradas e envio por e-mail com texto escrito pela IA.
- Página responsiva, que se ajusta ao tamanho da tela e funciona no celular e no computador.

No WhatsApp do morador:

- Aviso automático de chegada, com a transportadora e o código de rastreio.
- Lembrete depois de 3 dias, caso a encomenda não tenha sido retirada.
- Assistente de IA disponível a qualquer hora, que responde perguntas como "minha encomenda já chegou?" lendo a planilha em tempo real e lembrando o que já foi conversado.
- Uma surpresa escondida, de brincadeira, sobre futebol, só para a conversa ficar mais próxima e simpática.

## Resultados

Para o escopo de um projeto de faculdade, o RecebAI entregou o que se propôs.

- O WhatsApp como canal, com linguagem simples, permitiu que pessoas com pouca familiaridade com tecnologia soubessem de suas encomendas sem barreira técnica.
- O painel ficou simples e com identidade visual própria, e dá para usar sem treinamento.
- As funcionalidades planejadas foram entregues e funcionaram, inclusive no celular.
- O fluxo completo foi validado: o formulário grava na planilha, e o aviso e os lembretes saem sozinhos.
- Trocar OCR e agentes de entrada por código simples manteve os custos baixos, e mostrou que dá para montar uma solução útil a baixo custo.

O que o projeto indica, e que ainda precisa ser medido em uso real, é a redução de extravios e de viagens perdidas ao balcão.

## Próximos passos

1. Instalar o n8n em um servidor próprio, o que se chama self-hosted. Pode ser em um servidor local ou em um VPS, que é um servidor virtual alugado a baixo custo, com Docker, um programa que empacota o sistema para rodar do mesmo jeito em qualquer máquina. Isso acaba com o limite de 14 dias das contas de teste.
2. Mapear as prateleiras do galpão. O sistema geraria e imprimiria etiquetas com a prateleira de cada pacote, para o atendente achá-lo ainda mais rápido.
3. Expandir o modelo piloto para outras associações de moradores e ONGs, buscando apoio institucional para cobrir os custos iniciais.

---

## Minha participação

Participei ativamente destes pontos do projeto:

- o fluxo do agente conversacional, o assistente que responde os moradores no WhatsApp;
- o fluxo do dashboard e o fluxo de envio do relatório por e-mail ao gestor;
- os fluxos de cadastro.

## Equipe e créditos

O RecebAI é um trabalho em grupo. Os integrantes são Bruno, Pedro Henrique, Marcelo, Isabel e João Henrique.

O repositório original e o site publicado são do Bruno, em https://github.com/Bripper07/recebai. Esta cópia existe para reunir o projeto no meu portfólio, com a documentação e os vídeos de demonstração. O código do painel e os fluxos são do trabalho do grupo.

---

## Como rodar a interface

O `index.html` não tem dependências nem etapa de build. Basta abrir no navegador. Para apontar para a sua própria instância do n8n, troque a constante `API_BASE` no começo do script:

```javascript
const API_BASE = 'https://SEU_N8N.app.n8n.cloud/webhook';
```

Para reproduzir o backend, algumas coisas que deram trabalho:

- os celulares precisam ser salvos com o prefixo 55 do país, por exemplo `5521999990000`;
- o filtro de busca do Google Sheets precisa estar em modo Expression, e não Fixed;
- o nó que grava na planilha deve ler os campos com `$('Prepare Data').first().json.campo`, e não com `$json.campo`;
- a Evolution API 2.3.7 recebe o envio de mensagem no formato `{ "number": "...", "text": "..." }`;
- o webhook da Evolution API é configurado com um `POST` em `/webhook/set/NOME_DA_INSTANCIA`.

## Dados pessoais

O cadastro guarda nome, CPF e celular dos moradores. Neste repositório e nos vídeos aparecem só dados inventados. Em uso real, o acesso ao painel e à planilha precisa ficar restrito a quem administra o local, e as credenciais dos serviços devem ficar no cofre de credenciais do n8n, e não dentro dos arquivos dos fluxos.
