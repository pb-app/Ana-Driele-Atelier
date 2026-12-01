# 💐 Driele Penteados — Agenda & Financeiro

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

## Onde ficam os dados

Os dados ficam salvos no próprio aparelho (localStorage do navegador). Por isso:
- Faça **backup** em *Ajustes → Exportar backup* regularmente.
- Para passar para outro celular, exporte em um e importe no outro.
- Limpar os dados do navegador apaga as informações — tenha sempre um backup.

> Próximo passo possível: sincronizar com Firebase para usar o mesmo app em vários aparelhos ao mesmo tempo.

## Tecnologias

HTML, CSS e JavaScript puros, sem dependências. Um único `index.html` + service worker para uso offline.
