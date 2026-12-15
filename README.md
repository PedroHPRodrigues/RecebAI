<p align="center">
  <img src="logo.png" alt="RecebAI, plataforma de recebimento inteligente" width="420">
</p>

# RecebAI

Plataforma para organizar o recebimento de encomendas em comunidades e condomínios. O controle que antes dependia de anotação e de recado passa a ter um registro único, um aviso automático no celular do morador e um relatório para quem administra o local.

Projeto integrador do curso de Inteligência Artificial, feito em equipe. Este repositório é a minha cópia do projeto original, que está em https://github.com/Bripper07/recebai.

---

## A proposta

O RecebAI foi pensado para lugares que não têm uma estrutura profissional de portaria, em especial comunidades e regiões mais desfavorecidas. A proposta é dar a esses lugares o que um condomínio com sistema já tem: quem trabalha na portaria registra a encomenda em poucos campos, o morador é avisado assim que ela chega e quem administra enxerga o que está parado.

O morador não precisa instalar nenhum aplicativo novo: o aviso e o assistente funcionam no WhatsApp, que já está no celular dele.

## O problema que encontramos

Ao estudar como o recebimento de encomendas funciona nesses lugares, o grupo encontrou uma vulnerabilidade na manualidade dos processos. Quando tudo depende de uma pessoa anotar, lembrar e avisar, o processo fica frágil:

- o morador só descobre que a encomenda chegou se alguém o avisar;
- fica difícil saber o que chegou, quando chegou e para quem;
- a retirada não deixa registro de quem levou;
- encomendas esquecidas ficam paradas sem que ninguém perceba.

O RecebAI responde a cada ponto com automação. O registro vira um formulário, o aviso sai sozinho, a retirada guarda o nome de quem levou e um relatório separa o que passou do prazo.

## O que é o RecebAI

São quatro partes que conversam entre si.

- **Painel da portaria.** Página web onde se registra a encomenda, se acompanha a lista, se dá baixa na retirada e se cadastram os moradores.
- **Aviso no celular.** Assim que a encomenda é registrada, o morador recebe uma mensagem no WhatsApp.
- **Assistente de IA.** O morador conversa com um agente no WhatsApp e pergunta pelas suas encomendas. O agente lembra do que já foi dito na conversa.
- **Relatório do gestor.** Totais, tempo médio de retirada, volume por transportadora e por unidade, lista de encomendas paradas há mais de 3 dias e envio do relatório por e-mail. Todo dia às 9h, um fluxo avisa de novo os moradores com encomendas paradas há mais de 3 dias.

---

## Veja funcionando

Os vídeos usam o painel real do projeto, com a API simulada e dados sintéticos. As telas de celular são ilustrações e as respostas do assistente foram roteirizadas para a gravação. Clique na miniatura para abrir o vídeo.

### 1. Da portaria ao aviso no celular

<a href="docs/videos/01-da-portaria-ao-aviso.mp4"><img src="docs/videos/miniaturas/01.jpg" alt="Miniatura do vídeo 1: registro de uma encomenda no painel e a mensagem de aviso no celular do morador" width="560"></a>

Vídeo 1 (1:30). O porteiro registra uma encomenda, o nome do morador vem do cadastro e o aviso chega ao celular dele.

### 2. Perguntando ao assistente pelo celular

<a href="docs/videos/02-assistente-no-celular.mp4"><img src="docs/videos/miniaturas/02.jpg" alt="Miniatura do vídeo 2: conversa do morador com o assistente de encomendas" width="560"></a>

Vídeo 2 (0:53). O morador pergunta o que chegou e faz uma pergunta de acompanhamento. O assistente responde com os dados da planilha e lembra da conversa.

### 3. Entregando a encomenda e cadastrando moradores

<a href="docs/videos/03-retirada-e-moradores.mp4"><img src="docs/videos/miniaturas/03.jpg" alt="Miniatura do vídeo 3: baixa de uma retirada e cadastro de um novo morador no painel" width="560"></a>

Vídeo 3 (1:32). A retirada fica registrada com o nome de quem levou, o histórico e os números do painel se atualizam e um novo morador entra no cadastro.

### 4. O olhar do gestor: relatório e encomendas paradas

<a href="docs/videos/04-relatorio-do-gestor.mp4"><img src="docs/videos/miniaturas/04.jpg" alt="Miniatura do vídeo 4: relatório do gestor com as encomendas paradas e o lembrete ao morador" width="560"></a>

Vídeo 4 (1:19). O relatório da operação, a lista de encomendas esquecidas, o envio por e-mail e o lembrete automático ao morador.

---

## Como funciona por dentro

O painel é um único arquivo `index.html`. Ele não guarda nada: cada ação vira um pedido a um fluxo do n8n, uma ferramenta de automação em que se desenham os passos como blocos. Cada fluxo começa em um webhook, que é um endereço da internet que dispara o fluxo quando recebe um pedido. A planilha do Google Sheets faz o papel de banco de dados, e a Evolution API liga o n8n ao WhatsApp.

```
Porteiro (painel web) → fluxo do n8n → Google Sheets (grava a encomenda)
                                     → Evolution API → WhatsApp do morador (aviso)

Morador (WhatsApp) → Evolution API → fluxo do agente → Google Sheets (consulta as encomendas)
                                                     → modelo de IA com memória da conversa
                                                     → Evolution API → WhatsApp (resposta)

Agendador (todo dia às 9h) → fluxo de lembrete → Google Sheets (encomendas com mais de 3 dias)
                                               → Evolution API → WhatsApp (novo aviso)
```

## Funcionalidades

- Registro de encomendas pelo porteiro, com o nome do morador preenchido a partir do cadastro
- Notificação automática no WhatsApp ao registrar a encomenda
- Agente conversacional no WhatsApp, com memória da conversa
- Baixa de retirada com o nome de quem levou, a data e a hora
- Histórico das retiradas e números do dia no painel
- Lembrete automático para encomendas paradas há mais de 3 dias
- Relatório do gestor com métricas, gráficos por transportadora e por unidade e lista de encomendas paradas
- Envio do relatório por e-mail, com texto gerado por IA
- Cadastro de moradores com nome, CPF (opcional), celular e unidade
- Página responsiva, que funciona no celular e no computador

## Tecnologias

- Interface: HTML, CSS e JavaScript, publicados no GitHub Pages
- Automação e backend: n8n Cloud, com os fluxos exportados na pasta `workflows`
- Banco de dados: Google Sheets
- WhatsApp: Evolution API 2.3.7
- Inteligência artificial: OpenAI GPT-4o mini, com a memória simples (Simple Memory) do n8n
- E-mail: Gmail, conectado ao n8n por OAuth2

## Fluxos do n8n

O projeto tem 10 fluxos. Os sete primeiros estão exportados na pasta `workflows`.

1. Serve Frontend, que servia o HTML (desativado)
2. Listar Encomendas, `GET /recebai/encomendas`
3. Registrar Encomenda, `POST /recebai/encomendas`, com a notificação no WhatsApp
4. Confirmar Retirada, `POST /recebai/encomendas/retirar`
5. Stats, `GET /recebai/stats`
6. Cadastro de Moradores, `POST /recebai/moradores`
7. Listar Moradores, `GET /recebai/moradores`
8. Agente Conversacional, com o webhook do WhatsApp e a IA com memória
9. Reenvio de Notificação, agendado todo dia às 9h
10. Enviar Relatório por E-mail, `POST /recebai/relatorio/email`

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

O cadastro guarda nome, CPF e celular dos moradores. Neste repositório e nos vídeos aparecem só dados sintéticos. Em uso real, o acesso ao painel e à planilha precisa ficar restrito a quem administra o local, e as credenciais dos serviços devem ficar no cofre de credenciais do n8n, e não dentro dos arquivos dos fluxos.

## Equipe

Bruno, Pedro Henrique, Marcelo, Isabel e João Henrique. O repositório original é do Bruno: https://github.com/Bripper07/recebai
