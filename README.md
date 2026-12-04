# ✨ Ana & Driele Beauty Atelier — Agenda & Financeiro

Aplicativo web (PWA) para penteadistas organizarem a agenda de clientes e o financeiro.
Funciona no celular como um app instalado, inclusive sem internet.

## Funcionalidades

**Agenda**
- Calendário mensal com cores por procedimento, lista de próximos e histórico
- Cada agendamento tem: cliente, WhatsApp, data, horário, vários procedimentos, **quantidade de pessoas** por procedimento, valor por pessoa, local (estúdio ou domicílio/evento com endereço e taxa de deslocamento), desconto, status e observações
- Cálculo automático de total, duração estimada e horário de término
- Aviso de conflito de horário
- Status: Agendado → Confirmado → Concluído (ou Cancelado)
- Botão de WhatsApp que envia a confirmação pronta (data, hora, procedimentos, valores e Pix)
- Duplicar agendamento (bom para clientes que voltam)

**Financeiro**
- Recebido no mês, a receber (provisionado), despesas e lucro líquido
- Faturamento previsto, ticket médio, atendimentos e pessoas atendidas
- Faturamento por procedimento e por forma de pagamento
- Controle de sinal, pagamentos parciais e restante
- Lista de valores a receber, com destaque para atrasados
- Cadastro de despesas por categoria
- Exportação do mês em CSV (abre no Excel / Google Planilhas)

**Clientes**
- Lista gerada automaticamente com nº de atendimentos, total pago e próximo horário
- Atalhos para WhatsApp e novo agendamento

**Ajustes**
- Nome do negócio, chave Pix, meta mensal e % de sinal sugerido
- Tabela de procedimentos editável (nome, preço, duração, cor)
- Backup: exportar e importar os dados (.json)

## Como publicar no GitHub Pages

1. Entre em github.com e clique em **New repository** (ex.: `agenda-penteados`), deixe **Public**.
2. Clique em **uploading an existing file** e arraste todos os arquivos desta pasta
   (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`). Clique em **Commit changes**.
3. Vá em **Settings → Pages**, em *Branch* escolha `main` e pasta `/ (root)`, clique em **Save**.
4. Em 1–2 minutos o app estará em `https://SEU-USUARIO.github.io/agenda-penteados/`.
5. No celular, abra esse link e toque em **Adicionar à tela inicial**.

## Sincronização na nuvem (Firebase)

Com o Firebase configurado, o app pede login (e-mail e senha) e salva tudo no Firestore:
os dados aparecem em tempo real em todos os celulares que entrarem com a mesma conta,
e continuam funcionando sem internet (sincroniza quando a conexão volta). O ponto colorido
no topo mostra o estado: verde = sincronizado, amarelo = salvando, cinza = offline.

### Como configurar
1. Acesse https://console.firebase.google.com e crie um projeto (ex.: `driele-penteados`)
   **ou use um projeto que você já tem** — os dados ficam na coleção `penteados`, separada de outros apps.
   Nesse caso, NÃO substitua as regras existentes: acrescente o bloco `match /penteados/...` dentro delas.
2. **Authentication → Começar → Método de login → E-mail/senha → Ativar**.
3. **Firestore Database → Criar banco de dados** (modo produção, região `southamerica-east1`).
4. Na aba **Regras** do Firestore, cole o conteúdo de `firestore.rules` e publique.
5. **Authentication → Configurações → Domínios autorizados**: adicione `pb-app.github.io`.
6. **⚙️ Configurações do projeto → Seus apps → Web (</>)**: registre o app e copie o `firebaseConfig`
   para o arquivo `firebase-config.js`.
7. Abra o app, toque em **Criar conta**. Na primeira vez, os dados que já estavam no aparelho são enviados para a nuvem.

Estrutura no Firestore: `penteados/{uid}/agendamentos`, `penteados/{uid}/despesas`,
`penteados/{uid}/procedimentos` e `penteados/{uid}/meta/config`.

Sem o `firebase-config.js` preenchido, o app continua funcionando no modo local.

## Atelier com duas profissionais

- Cada profissional (Driele — penteado, Ana — maquiagem) entra com o **próprio Google** e tem o **financeiro só dela**
  (pagamentos, despesas, valores e preços ficam em `penteados/{uid}`).
- A **agenda é compartilhada**: cada uma vê os horários da outra com nome da cliente, horário e serviço — sem valores
  (`atelier/{idDoAtelier}/agenda`).
- **Agendar para a outra**: o horário entra como *Aguardando aprovação* para ela, que recebe o aviso, edita e aprova.
- **Pacote (cabelo + make)**: um agendamento cria também o horário da outra profissional para a mesma cliente.
- **Ficha da cliente compartilhada**: cabelo (Driele) e pele, tom e alergias (Ana) em `atelier/{id}/clientes`.
- A Driele é a administradora: em **Ajustes → Adicionar profissional** convida a Ana pelo e-mail Google dela.

## Secretária (acesso com aprovação)

- A **dona** entra com **Entrar com Google** e tem acesso a tudo.
- Em **Ajustes → Equipe**, a dona cria um **usuário e senha** para a secretária (não precisa de conta Google).
- A secretária entra pela parte **Agenda / agendamento** da tela de entrada e vê só **Agenda** e **Clientes**
  (sem valores recebidos, financeiro ou ajustes). Ela pode trocar a própria senha.
- Os agendamentos dela ficam **Aguardando aprovação**; a dona toca em **Aprovar** ou **Recusar**.
- Esqueceu a senha? A dona remove o acesso e cria outro (com outro nome de usuário).

> Depois de atualizar o app, publique o conteúdo atual de `firestore.rules` no Firebase
> (Firestore → Regras). Sem isso a secretária não consegue acessar.

## Fotos do atendimento

Cada agendamento tem 2 fotos do **cabelo atual** e 2 de **referência**. As fotos são reduzidas
(até 1080 px, ~100–400 KB) e salvas no Firestore (`penteados/{uid}/fotos`), sem precisar do Firebase Storage
(plano pago). Só funcionam conectado à nuvem. A secretária pode adicionar fotos nos próprios pedidos pendentes.

## Onde ficam os dados (modo local)

Os dados ficam salvos no próprio aparelho (localStorage do navegador). Por isso:
- Faça **backup** em *Ajustes → Exportar backup* regularmente.
- Para passar para outro celular, exporte em um e importe no outro.
- Limpar os dados do navegador apaga as informações — tenha sempre um backup.


## Tecnologias

HTML, CSS e JavaScript puros + Firebase (Authentication e Firestore com cache offline). Um único `index.html` + service worker para uso offline.
