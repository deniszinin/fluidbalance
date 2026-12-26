# Diário miccional: Fluid Balance 1.3 está na App Store
Source: https://fluidbalanceapp.com/pt-br/blog/fluid-balance-1-3/
Published: 2026-12-09 · Novidade · Por Denis Zinin, desenvolvedor do Diário miccional: Fluid Balance.

A versão 1.3 está na App Store. Ela traz três coisas que vocês pediram por e-mail e nas avaliações: marcar uma vontade ou uma perda que veio sem ida ao banheiro, contar a noite pelo seu próprio sono em vez de horários fixos, e importar um CSV de volta para o diário. E seis idiomas novos.

## Vontade e perdas, separadas das micções

Até agora, uma vontade ou uma perda só podia ser registrada junto com uma micção: a vontade como avaliação num registro de micção, a perda na nota dele. Se você segurou uma vontade ou teve uma perda e não chegou a ir ao banheiro, não havia onde marcar. Agora há: uma marcação própria, sem micção.

Com bexiga hiperativa ou perdas, o que acontece entre as micções também importa para o médico: uma vontade súbita que você conseguiu segurar, ou uma perda quando você tossiu, riu ou se levantou. Um diário para [bexiga hiperativa e perdas](https://fluidbalanceapp.com/blog/bladder-diary-for-overactive-bladder-and-leaks/) registra as duas coisas.

Ligue nos ajustes: **Vontade e escapes sem micção**. A partir daí, a tela «Micção» ganha uma linha abaixo das quantidades, **Sem micção**, com **Vontade** e **Escapou**. Continuam sendo dois toques: «Micção», depois «Vontade» ou «Escapou». A marcação é salva na hora, com «Desfazer», como uma quantidade.


No diário ela tem uma linha própria, com um círculo vazio e sem volume. Toque nela para mudar a hora, acrescentar uma nota («tossindo», «no caminho de casa»), trocar entre «Vontade» e «Escapou», ou apagar.

**Os seus números continuam os mesmos.** Uma vontade ou uma perda não é uma micção, então não entra em INGERIDO / ELIMINADO / BALANÇO, nas micções por dia, nas micções noturnas nem no intervalo entre micções. Um dia só com marcações assim não conta como dia com registros: senão a média de micções por dia iria baixando aos poucos, e uma célula vazia nas estatísticas deixaria de significar «nesse dia não houve diário».

**Onde elas aparecem.** No relatório PDF, um bloco «Sem micção» na primeira página traz a média por dia e o total, e cada marcação fica no seu horário na lista de todos os registros. No CSV elas são linhas próprias com o tipo `urge` ou `leak`; as colunas não mudaram, então uma planilha feita com a exportação antiga continua funcionando.

Uma perda no caminho do banheiro continua pertencendo àquela micção: avalie com **4, Não deu tempo**, na [intensidade da vontade da 1.2](https://fluidbalanceapp.com/blog/fluid-balance-1-2/). «Escapou» é para as perdas sem micção depois.

Desligado por padrão. Enquanto você não ligar, nada muda.

## A noite, pelo seu horário de sono

Agora você pode dizer ao app quando a sua noite começa e termina, e ele conta as micções noturnas pelo seu sono, não pelos mesmos horários para todo mundo.

**Por que isso importa.** A International Continence Society define a noite pelo sono, não pelo relógio: é o período principal de sono da pessoa, de quando ela adormece até a hora em que pretende se levantar.[1] Até agora o app considerava noite, para todos, o intervalo das 22:00 às 07:00. Se você dorme da meia-noite às oito ou deita às nove, parte das suas [micções noturnas](https://fluidbalanceapp.com/blog/bladder-diary-for-nocturia/) caía no dia e parte das diurnas caía na noite. Esse ajuste foi pedido numa avaliação na App Store, e agora ele está aqui.

**Como ajustar.** Nos ajustes há uma linha **Sono**: quando você costuma deitar, das 18:00 às 02:00, e quando levanta, das 04:00 às 12:00, de hora em hora. Enquanto você não mudar, a noite continua sendo 22:00–07:00, como antes.


A janela é uma regra de contagem, então vale também para os dias passados: mude-a, e as micções noturnas são recontadas por ela em todo o seu histórico, nas estatísticas e no relatório. Os gráficos das estatísticas sombreiam a noite por ela; o PDF a imprime — «Noite: micção entre 23:00 e 07:00» — para que quem lê o relatório saiba qual noite foi contada; e a coluna `is_night` do CSV segue essa janela.

## Importar um CSV

Agora um CSV vai e volta: além de exportar, você pode carregá-lo de volta no diário em **Ajustes → Importar CSV**. Isso torna possível um backup de verdade, se você faz um: exporte o diário e traga-o de volta quando precisar, no mesmo iPhone ou num novo, mesmo sem iCloud.

Você também pode tentar trazer registros de outro app. Se a exportação dele tiver a hora, o tipo de registro e o volume, organize-os numa planilha nas colunas do nosso CSV — `date` (2026-12-09), `time` (07:30), `type` (`intake` ou `output`) e `volume_ml` (em ml) — e a importação vai lê-los.


Antes de salvar qualquer coisa, você vê o que há no arquivo: quantos registros novos, quantas vontades e perdas, que dias ele cobre, quantos registros já estão no diário e quantas linhas não deu para ler. Um toque em «Importar» salva tudo.

Importar o mesmo arquivo duas vezes não acrescenta nada: um registro que já está no diário, com o mesmo minuto, tipo e volume, é ignorado. A importação é grátis, como a exportação.

## Seis idiomas novos

Agora o app diz olá em mais seis idiomas:

- 🇳🇱 **Hallo!** — holandês
- 🇳🇴 **Hei!** — norueguês
- 🇩🇰 **Hej!** — dinamarquês
- 🇫🇮 **Moi!** — finlandês
- 🇵🇹 **Olá!** — português (Portugal)
- 🇹🇷 **Merhaba!** — turco


Com isso são vinte. A página na App Store e o relatório PDF também estão em cada um deles; o CSV continua em inglês, para que um arquivo abra do mesmo jeito em qualquer lugar.

Também na 1.3: várias correções pequenas.

## O que não mudou

O rótulo de privacidade na App Store continua «Dados não coletados»: sem conta, sem servidor, sem análise dentro do app, sem código de terceiros. Os registros vivem no seu aparelho e, se você ligar, no seu próprio banco privado do iCloud — a [política de privacidade](https://fluidbalanceapp.com/privacy/) tem os detalhes. O app continua sem diagnosticar, sem comparar os seus registros com qualquer norma e sem lembrar você de beber; uma vontade ou uma perda é uma marcação que você fez, e o que ela significa se conversa com o seu médico. Registrar, Hoje, as estatísticas, os widgets, o Apple Watch, o iCloud, a exportação e a importação CSV continuam grátis, e o Pro continua sendo uma compra única, não assinatura.

## Requisitos

iPhone com iOS 18 ou mais recente, iPhone Duo incluído. Apple Watch com watchOS 11 ou mais recente. No iPad funciona como app de iPhone. Categoria na App Store: Medicina.

Dúvidas ou pedidos: a [ajuda](https://fluidbalanceapp.com/support/) tem as respostas para as mais comuns e o endereço para escrever.

## Fontes

1. Hashim H, Blanker MH, Drake MJ, et al. International Continence Society (ICS) report on the terminology for nocturia and nocturnal lower urinary tract function. Neurourol Urodyn. 2019;38(2):499–508. https://doi.org/10.1002/nau.23917
