# Sistema Cambuí - Produção Diária

Sistema local para lançar e acompanhar a produção diária somente da Usina Cambuí.

## Abrir

Abra o arquivo `index.html` no navegador.

## Regras de lançamento

- A aba `Metas Diárias` cadastra as metas usadas no dashboard e na conferência do dia.
- Frentes próprias têm meta por frente. No lançamento diário, essa meta é dividida automaticamente pela quantidade de colhedoras com produção lançada naquela frente.
- Frentes terceiras têm meta por frente.
- Transporte Próprio e Transporte Terceiro têm meta diária por tipo.
- Frentes próprias de colheita: `Frente 4001`, `Frente 4002` e `Frente 4003`.
- Nas frentes próprias, clique na frente e informe a frota da colhedora e a produção.
- Frentes terceiras de colheita: `Frente 4007` e `Frente 4009`.
- Nas frentes terceiras, clique na frente e informe somente a produção da frente.
- Transporte Próprio recebe somente a produção diária.
- Transporte Terceiro recebe somente a produção diária.
- Em cada frente de colheita, é possível importar foto/imagem, PDF, Excel, CSV, TXT, HTML ou JSON.
- O importador procura colunas como `frota`, `colhedora`, `equipamento`, `produção`, `producao`, `toneladas`, `quantidade` ou `total`.
- Para o relatório `Colhedora e Dias Trabalhados`, o sistema reconhece `Código` como frota/máquina e `Toneladas Colhidas` como produção.
- Fotos e PDFs escaneados são lidos por OCR; PDFs digitais e Excel são lidos diretamente quando possível.

## Recursos

- Dashboard separado da tela de preenchimento.
- Dashboard com seleção de período, acumulado do mês, acumulado total, gráfico de meta do período, produção por tipo, produção por frente e ranking das colhedoras próprias.
- Cadastro de metas separado do dashboard.
- Cadastro diário por tipo de produção.
- Histórico salvo no navegador.
- Salvamento local no `localStorage` e sincronização opcional com Firebase Firestore.
- Edição, exclusão, importação JSON, exportação JSON/CSV e impressão.
- Exportação JSON inclui lançamentos e metas cadastradas.
- Painel para configurar o Firebase, testar conexão, enviar toda a base ao Firebase e baixar a base do Firebase.
- Backup local por arquivo JSON para restaurar os dados mesmo sem acesso ao banco.
- Relatórios avançados com destaques do período e resumo diário.
- Fila de sincronização pendente para modo offline.
- Auditoria local das principais ações do sistema.
- Backups automáticos versionados para recuperação rápida.
- Gestão de múltiplas safras por ano (ex.: Safra 2026, Safra 2027), mantendo cada safra em base separada no navegador e no Firebase.

## Troca de Ano da Safra (ex.: 2026 para 2027)

- No topo do sistema (ao lado de `Usina fixa · Cambuí`) há o seletor **Ano da safra** e o botão **+ Nova safra**.
- Na aba **Histórico**, o painel **Gestão de Safras (Troca de Ano)** lista todas as safras cadastradas, quantidade de dias lançados, status (`Em andamento` ou `Finalizada`) e ações para abrir, finalizar/reabrir ou baixar backup JSON.
- Ao clicar em **+ Nova safra** (ex.: para criar a **Safra 2027**):
  - Todos os dados da **Safra 2026** (lançamentos diários, tempo de pátio, paradas, reduções, máquinas, fechamentos e metas) permanecem intactos no navegador e no Firebase (`productionApps/cambui`).
  - É possível marcar automaticamente a Safra 2026 como **Finalizada**, baixar um backup JSON de segurança da Safra 2026 e escolher se deseja copiar as **Metas Diárias** e parâmetros de **Necessidade CM** para a nova safra.
  - A nova safra (ex.: **2027**) inicia com base limpa e é salva de forma isolada no navegador e no Firebase (`productionApps/cambui-2027`), com a lista de safras sincronizada entre computadores (`productionApps/cambui-safras`).
- A **Safra 2027** já vem pré-cadastrada com o planejamento oficial (`15/04/2027` a `17/10/2027`, `186` dias de safra, `1.941.161 t` de moagem prevista e parâmetros industriais de referência).
- Na aba **Metas Diárias**, além de editar as datas e o previsto mensal, você pode **adicionar, renomear ou remover frentes próprias e terceiras** de forma independente para cada safra (por exemplo, alterar as frentes da Safra 2027 sem afetar as frentes de 2026). A alteração atualiza automaticamente Lançamento Diário, Metas, Relatórios, Tempo de Pátio, Produção das Máquinas, Necessidade CM e importação por OCR/PDF.
- Você pode voltar para a **Safra 2026** a qualquer momento pelo seletor no topo para consultar dashboards, relatórios gerenciais, PDFs e CSVs.

## Backup e Firebase

- Sem configuração do Firebase, o sistema continua funcionando 100% local no navegador.
- O sistema já vem pré-configurado para o projeto Firebase `procucaodiaria`.
- Na aba `Histórico`, preencha `API Key`, `Auth Domain`, `Project ID`, `Storage Bucket`, `Messaging Sender ID` e `App ID`.
- Clique em `Salvar configuracao` para guardar os dados do Firebase localmente no navegador.
- Clique em `Testar conexao` para validar o acesso ao Firebase.
- Depois disso, novos salvamentos de lançamentos e metas ficam gravados localmente e também no Firebase.
- Use `Exportar backup JSON` para gerar um arquivo de segurança com metas e lançamentos.
- Use `Importar backup JSON` para restaurar os dados do arquivo local.
- Use `Enviar para Firebase` para subir toda a base atual ao banco.
- Use `Baixar do Firebase` para trazer ao sistema os dados que estão salvos no banco.
- Se aparecer `permission-denied`, o projeto Firebase está com regras do Firestore bloqueando gravação.
- Se a internet cair, o sistema continua salvando localmente e coloca a sincronização na fila.
- Use `Sincronizar pendencias` para reenviar tudo que ficou aguardando conexão.
- Use `Gerar backup agora` para criar um snapshot local imediato da base.
- Na aba `Histórico`, os painéis `Backups automáticos` e `Auditoria recente` ajudam na recuperação e rastreio das ações.

## Regras do Firestore

Use regras temporárias como abaixo para validar o sistema no Firebase Console:

```txt
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

Depois que confirmar o funcionamento, o ideal é restringir essas regras para acesso autenticado.

Os dados continuam gravados no `localStorage` do navegador usado para abrir o sistema, mesmo quando a sincronização com Firebase estiver ativa.
