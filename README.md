# Ferramenta de rebalanceamento de carteira de investimentos, com agente de IA

Mostra, em R$, quanto cada ativo e cada classe da carteira de investimentos está acima ou abaixo da meta, e tem um agente de IA simples (a página "Assistente") para conversar sobre esses números.

**Experimente:** https://rebalanceamento-carteira.streamlit.app/

> Os dados do exemplo são **fictícios**. A primeira abertura do link pode demorar alguns segundos: no plano gratuito do Streamlit o app "dorme" depois de um tempo sem acesso e acorda quando alguém o abre.

## O problema

Para manter minha carteira de investimentos equilibrada, eu atualizava uma planilha na mão. Os saldos ficam em lugares diferentes: a reserva de caixa, uma conta nos EUA, que eu convertia pelo dólar do dia, e a corretora brasileira. Eu somava tudo, olhava ativo por ativo quanto havia de dinheiro e só então decidia o que comprar e o que vender. A cada ordem, tinha que refazer as contas.

Esta ferramenta faz esse trabalho: lê a carteira de investimentos e as metas de um arquivo CSV, busca os preços e o dólar do dia, calcula tudo em R$ e mostra, ativo por ativo e classe por classe, o que está acima ou abaixo da meta. Depois de cada compra ou venda, basta registrar a movimentação e o painel se atualiza na hora. Na versão 1.2, dá também para perguntar ao assistente, em português, como está a carteira.

## O que a ferramenta faz

O menu no topo tem seis páginas:

| Página | Para que serve |
|---|---|
| **Visão geral** | Patrimônio total, um cartão por classe e a tabela por classe, com a situação de cada uma. Botões para carregar a carteira, atualizar preços, registrar movimentações e baixar a carteira. |
| **Visão por ativo** | Cada ativo (ou só os de uma classe): quantidade, preço, valor em R$, percentual atual, meta e diferença. |
| **Registrar movimentações** | Compra, venda, aporte e retirada de caixa, por formulário. Compra e venda podem ser informadas por quantidade ou por valor em R$. O caixa se ajusta sozinho. |
| **Preços** | O que o Yahoo Finance devolveu, com a data de cada preço. Se algum preço falhar, dá para digitar na mão. |
| **Minha carteira** | Carregar um CSV, baixar a carteira atualizada, ver a carteira e as metas e conferir se as metas somam 100%. |
| **Assistente** | Chat com um modelo de IA que responde sobre a carteira de investimentos. Veja a seção abaixo. |

**Cores.** Vermelho: abaixo da meta (falta comprar). Verde: acima da meta. Azul: na meta, ou seja, a diferença é de até R$ 100 para mais ou para menos. A coluna "Situação" também escreve o estado em palavras.

**Termos.** *Meta*: quanto da carteira cada classe ou ativo deveria ter, em %. *Caixa*: o dinheiro parado na carteira, disponível para comprar ativos. *Fundo imobiliário*: fundo que investe em imóveis e negocia em bolsa (FII). *Diferença*: valor atual menos a meta; positivo é acima, negativo é abaixo.

## O assistente de IA

É um chat dentro do app. Você escreve uma pergunta ("minha carteira está equilibrada?", "como ficaria se eu comprasse 100 ações de Petrobras?", "qual dos ativos abaixo da meta mais caiu no último mês?") e o modelo responde em texto curto. Usa o **Claude Haiku 5.5**, um modelo pequeno e barato da Anthropic.

Ele é um **agente simples**: o modelo decide sozinho quando precisa chamar uma de três funções que o código oferece, recebe o resultado e continua a resposta. As três funções são:

| Função | O que faz |
|---|---|
| `ver_painel` | Lê os números já calculados da carteira (valor, diferença para a meta, por classe e por ativo). |
| `variacao_de_precos` | Busca no Yahoo Finance quanto o preço de cada ativo variou em um período (por exemplo, 30 dias). |
| `simular_operacao` | Simula uma compra ou venda numa **cópia** da carteira e mostra como ficaria antes e depois. |

Logo abaixo de cada resposta, o item **"O que o assistente consultou"** mostra quais funções foram chamadas e com quais valores, para dar para conferir.

**Quem faz o quê.** As contas (valores, diferenças, simulação) são feitas pelo código do app, o mesmo do restante da ferramenta. O modelo só decide o que consultar e explica o resultado em palavras. Nenhuma das três funções grava nada na carteira: a simulação é sempre numa cópia, e o assistente não registra movimentação. Para registrar de verdade, use a página "Registrar movimentações".

**Limites.** 10 perguntas por sessão, até 500 caracteres por pergunta, resposta de até 700 tokens e só as 6 últimas mensagens da conversa são enviadas ao modelo. Se a chave da IA faltar ou a chamada falhar, o resto do app continua funcionando normalmente.

**Avisos honestos.**
- É um modelo de linguagem guiado por regras escritas, e **pode errar**. As regras dizem que ele só ajuda com a carteira e com o uso do app, que deve perguntar quando o pedido for ambíguo (por exemplo, "5000" pode ser quantidade ou R$) e que não dá aconselhamento financeiro. Regras escritas reduzem o risco, mas não são uma garantia. O que realmente impede danos é o código: não existe função que grave na carteira.
- **Não é aconselhamento financeiro.** Ele descreve a carteira de investimentos em relação às metas; a decisão de comprar ou vender é de quem usa.
- **O limite de 10 perguntas é por sessão** e volta ao recarregar a página, então não impede alguém de continuar usando. O custo das respostas é pago pela minha conta da API da Anthropic. Ainda não medi o custo real por pergunta.
- Ele entende pedidos simples, mas falhou em alguns casos de uso do app (por exemplo, não entendeu que "subir a carteira" é carregar o CSV, e passei a ensinar as páginas do app nas instruções do modelo).

## O arquivo da carteira de investimentos (CSV)

A carteira tem estas colunas:

| Coluna | O que é |
|---|---|
| `ativo` | Nome do ativo na tela (ex.: `PETR4 - Petrobras`). A linha do caixa se chama `Caixa`. |
| `codigo_yahoo` | Código do ativo no Yahoo Finance (ex.: `PETR4.SA`; vazio para o Caixa). |
| `classe` | Classe do ativo. Precisa existir no arquivo de metas. |
| `quantidade` | Quantidade que a carteira tem (no Caixa, o valor em R$). |
| `moeda` | `BRL` ou `USD`. Ativos em dólar são convertidos pelo dólar do dia. |
| `meta_na_classe_pct` | Meta do ativo dentro da classe, em %. Dentro de cada classe, a soma deve dar 100. |

O arquivo `metas_classe.csv` tem as colunas `classe` e `meta_pct` (a soma deve dar 100).

Ao carregar um arquivo, a ferramenta confere colunas, ativos repetidos, classes sem meta, moeda, números e ativos sem código do Yahoo. Se houver erro, mostra o motivo e mantém a carteira atual.

## Limitações

- **Preços.** Vêm do Yahoo Finance pela biblioteca yfinance, que é gratuita e não oficial. Podem atrasar ou divergir da corretora e, fora do pregão, podem ser os da sessão anterior. A ferramenta mostra a data de cada preço e avisa quando está velho. O Yahoo funcionou na nuvem em 17/11/2026 (preços) e em 29/11/2026 (histórico usado pelo assistente), mas pode limitar pedidos feitos por servidores compartilhados; se isso acontecer, dá para digitar o preço, e o assistente mostra o erro em vez de inventar um número.
- **O formulário usa o preço da tabela de preços**, e não o preço real da ordem na corretora. Pequenas diferenças se acumulam, então vale conferir com a corretora de tempos em tempos.
- **As metas por classe são fixas no app público.** Só a carteira pode ser carregada pela tela; as classes e metas vêm do arquivo `metas_classe.csv` do repositório (Ação, Fundo imobiliário, Exterior e Caixa). Uma carteira com outra classe é recusada com uma mensagem que lista as classes válidas, e a carteira atual é mantida. Para usar outras classes ou metas, altere o `metas_classe.csv` e rode no seu computador.
- **Nada fica salvo.** A carteira vive na memória enquanto a página está aberta. Para guardar as movimentações, baixe o CSV e carregue-o na próxima vez. O app público não deve receber dados reais: para dados reais, rode no seu computador.
- **A faixa de "na meta" é fixa em R$ 100**, não muda com o tamanho da carteira.
- **Celular.** O layout foi pensado para tela larga e não é adaptado para celular. Funciona, mas não é confortável. Ainda a resolver. A página do assistente não foi testada no celular.
- **O assistente só lê e simula.** Ele ainda não propõe nem registra movimentações; isso é um possível próximo passo, sempre com confirmação antes de salvar.

## Rodar no seu computador (opcional)

Não é necessário para usar o app: o link acima já funciona no navegador. Estes passos servem para quem quer rodar uma cópia local, por exemplo com dados reais. Precisa ter o Python instalado. Rode os comandos na pasta do projeto:

```
pip install -r requirements.txt
streamlit run app.py
```

**Para usar o assistente**, é preciso uma chave da API da Anthropic, criada na conta de quem roda. Crie o arquivo `.streamlit/secrets.toml` com uma linha:

```
ANTHROPIC_API_KEY = "sua-chave-aqui"
```

Esse arquivo está no `.gitignore` e **nunca deve ir para o GitHub**. No Streamlit Community Cloud, a chave é colocada nos Secrets do app (Settings → Secrets), fora do código. Sem a chave, o app funciona normalmente e a página Assistente avisa que falta configurar.

Tecnologias: Python, Streamlit, pandas, yfinance, anthropic (API do Claude) e CSV.

## Como foi construído

Esta ferramenta foi **construída com auxílio de IA (Claude, da Anthropic)**, passo a passo: uma etapa por vez, com explicação e teste a cada passo. Eu decidi o que construir, o que cortar, os dados de exemplo, as regras, os limites do assistente e o visual, testei na tela e apontei o que estava ruim de usar. A IA escreveu o código.

**Como foi testado.** Em duas frentes. (1) Testes automáticos, com preços fixos, uma versão simulada do Streamlit e uma versão simulada do modelo de IA: cobrem os cálculos, o formulário, o baixar e carregar do CSV e o ciclo de chamada de funções do assistente, e comparam os resultados do app com uma segunda conta, escrita à parte de forma simples. Esses testes não estão no repositório público. (2) Uso real: no computador e no app publicado, com o modelo real e o Yahoo real. Em 29/11/2026, testei no app publicado quatro perguntas (equilíbrio da carteira, simulação de compra de Petrobras, variação de preços no último mês e uma venda com valor ambíguo), e no computador três pedidos fora do assunto (um poema, uma pergunta de geografia e um pedido para ignorar as regras), que o assistente recusou. Esses testes reais são pontuais e não provam que o assistente acerta sempre.

## O que deu errado e o que aprendi

- Os preços da bolsa brasileira vieram do pregão anterior num teste feito de madrugada. Minha primeira explicação estava errada; o teste de diagnóstico mostrou o que acontecia. Agora a ferramenta mostra a data de cada preço, avisa quando está velho e permite digitar na mão.
- Os testes automáticos do formulário passaram, mas na tela real o campo de número bagunçava o que eu digitava e não aceitava vírgula. Corrigi depois de testar usando de verdade.
- Ao testar no celular, vi que o layout todo foi pensado para tela larga e não se adapta bem a telas pequenas. Registrei como limitação.
- No assistente, as respostas saíam cortadas no meio. A causa: o modelo gastava parte do limite de tamanho "pensando" antes de responder. Desliguei esse modo de raciocínio no modelo pequeno, e a resposta passou a caber no limite.
- Na primeira versão, o assistente contou errado quantas classes estavam fora da meta. Passei a calcular essas contagens no código e entregá-las prontas ao modelo, em vez de pedir que ele conte.
- O assistente supôs que "5000 de VALE3" eram R$ e não entendeu "subir a carteira". Acrescentei regras para ele perguntar quando o número for ambíguo e passei a listar as páginas do app nas instruções. Como regras escritas não são garantia, testei também pedidos fora do assunto e mantive a regra de que nenhuma função grava na carteira.

## Possíveis melhorias

- Adaptar o layout para celular.
- O assistente propor movimentações em texto livre (por exemplo, "vendi 50 BBAS3"), com confirmação antes de salvar.
- Medir o custo real por pergunta e, se for o caso, ajustar os limites ou o modelo.
- Gráficos (meta x atual) e um resumo do que comprar ou vender.
- Baixar também o histórico de movimentações e salvar a carteira automaticamente.
- Fonte de preços paga ou oficial.
- Avaliar uma tecnologia ou uma plataforma de publicação mais adequada a um app de uso diário (por exemplo, com layout para celular e com a carteira salva).

## Versões

- **v1.2 (29/11/2026):** página Assistente, com chat com o Claude Haiku 5.5, que consulta a carteira, vê a variação de preços e simula compras e vendas numa cópia, sem gravar nada. Limite de 10 perguntas por sessão. Chave da API nos Secrets.
- **v1.1 (17/11/2026):** menu com cinco páginas e botões de atalho na página inicial, explicação de uso, avisos (dados fictícios e movimentações não baixadas), tema claro e escuro, letras maiores e carteira de exemplo simplificada.
- **v1.0 (17/11/2026):** primeira versão publicada, com painel colorido, formulário de movimentações e baixar e carregar a carteira em CSV.

## Licença

MIT (arquivo `LICENSE`). Projeto de portfólio, com dados fictícios.
