# Política de Privacidade — Meet Daily Manager

**Última atualização:** 28 de junho de 2026

O **Meet Daily Manager** é uma extensão para o navegador que ajuda equipes a
organizar e cronometrar reuniões diárias (daily stand-ups) no Google Meet.

Levamos sua privacidade a sério. Esta política explica, de forma transparente,
quais dados a extensão acessa, como eles são usados e por que **nada é enviado
para fora do seu navegador**.

## Resumo

- A extensão **não coleta** dados pessoais.
- A extensão **não transmite** nenhuma informação para servidores externos.
- A extensão **não vende** nem compartilha dados com terceiros.
- A extensão **não usa** analytics, rastreadores ou cookies de terceiros.
- Todo o processamento e armazenamento ocorre **localmente** no seu navegador.

## Dados acessados pela extensão

Para cumprir seu único propósito, a extensão acessa localmente:

1. **Nomes dos participantes da reunião** — lidos diretamente do conteúdo da
   página do Google Meet (DOM) para montar a fila de fala da daily.
2. **Informações da aba do Google Meet** — usadas apenas para identificar a aba
   ativa do Meet e o código/caminho da sala, a fim de associar a sessão correta.
3. **Dados gerados pelo uso** — fila de participantes, tempos de fala, status
   (falou/atenção/excedeu/sem fala), impedimentos, resumo e histórico das
   dailies, além das suas preferências (tempos de atenção/limite e tema).

## Como os dados são usados e armazenados

- Os dados acima são usados **exclusivamente** para exibir o painel da extensão,
  controlar o cronômetro e gerar resumo/histórico da reunião.
- Todo armazenamento é feito via **`chrome.storage.local`**, ou seja, **apenas
  no seu próprio navegador/dispositivo**.
- A extensão **não possui servidores**, **não faz requisições de rede** para
  enviar dados e **não executa código remoto**.

## Exportação de dados

A funcionalidade de **exportar em CSV** gera um arquivo localmente e o salva
através do próprio navegador, sob seu controle. O arquivo não é enviado a
nenhum lugar — você decide onde guardá-lo ou com quem compartilhá-lo.

## Permissões e justificativas

- **`storage`** — salvar localmente o estado da daily, configurações e histórico.
- **`tabs`** — localizar a aba ativa do Google Meet (restrito a
  `https://meet.google.com/*`) para solicitar a lista de participantes.
- **`sidePanel`** — exibir o painel persistente da extensão ao lado da reunião.
- **Acesso ao host `https://meet.google.com/*`** — injetar o script que detecta a
  reunião e lê os nomes dos participantes na página do Meet.

Nenhuma dessas permissões é usada para coletar, transmitir ou monetizar dados.

## Compartilhamento com terceiros

Não há compartilhamento de dados com terceiros. Nenhum dado é vendido,
transferido ou utilizado para fins não relacionados ao único propósito da
extensão, tampouco para avaliação de crédito ou empréstimos.

## Retenção e exclusão de dados

Os dados ficam armazenados localmente até que você os remova. Você pode apagá-los
a qualquer momento ao:

- usar o botão **"Limpar"** do histórico dentro da extensão; ou
- remover/desinstalar a extensão do navegador, o que apaga os dados associados.

## Alterações nesta política

Podemos atualizar esta política periodicamente. A data de "Última atualização" no
topo indicará a versão vigente.

## Contato

Em caso de dúvidas sobre privacidade, entre em contato pelo e-mail de suporte
informado na página da extensão na Chrome Web Store.
