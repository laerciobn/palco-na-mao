# Guig Music — publicar no GitHub Pages

Versão web completa e vazia do **Guig Music**. Cada usuário preenche os próprios dados, que ficam somente no navegador do aparelho dele. Não há usuário, senha nem banco de dados do criador.

Criado por **Laércio Nascimento** · Suporte no WhatsApp: **86 9 9998 9999**

## Correção v2.9.2 — orçamento futuro visível

- Orçamento de ano futuro aparece em Orçamentos, Agenda, Financeiro (sem entrar no saldo) e Relatórios por período, inclusive no tipo Eventos com origem “Orçamento”.
- Aviso na tela de relatórios para conferir tipo/status/período; relatório vazio mostra quantos orçamentos/eventos existem no período.
- Correção de cache: service worker registrado como `sw.js?v=2.9.2`, para sair da v2.8.0 presa no atalho.

## Atualizar no repositório atual (recomendado)

1. Descompacte o ZIP.
2. No repositório `laerciobn/palco-na-mao`, **Add file → Upload files**.
3. Envie `index.html`, `sw.js`, `README.md` e a pasta `assets` inteira, substituindo os antigos.
4. **Commit changes**. Usuários dão F5 / fecham e abrem o atalho.
5. Dados salvos no celular são preservados (mesma chave de armazenamento). Backup antigo também restaura.

> Manter o repositório `palco-na-mao` preserva o link https://laerciobn.github.io/palco-na-mao/ e os atalhos já criados. Renomear o repositório muda o link; fazer só com aviso e backup dos usuários.

## Pacote Ajuda e suporte (FAQ) — v2.3.0 sugerida

Pacote **acumulativo**: já leva tudo dos pacotes anteriores (relatório individual por músico/staff, Google Maps, lembrete 1h antes e chave Pix). Publicar só este ZIP basta — não precisa publicar os pacotes anteriores antes.

- Botão **❓ Ajuda** bem visível no topo de todas as telas, nas Ações rápidas do Início e no menu **Mais › Ajuda e suporte**.
- Tela de ajuda com **busca por palavra** (funciona sem acento: buscar "cache" acha "cachê"), atalhos rápidos (Atalho, Backup, WhatsApp, Pix, PDF, Lembrete) e perguntas/respostas curtas em português simples: atalho Android/iPhone, atalho com nome/logo antigos (backup antes de apagar), perfil da banda, agenda/festa, fixos/freelance/retirar/cachê editável, WhatsApp direto, imagem da agenda, relatório por pessoa, Maps, lembrete 1h (limites, sem push), Pix, financeiro/Saldo, orçamento, contrato/recibo em PDF, backup/restaurar, dados só no aparelho sem conta, atualizar fechando e abrindo, e suporte.
- Botão **Suporte no WhatsApp · 86 9 9998 9999** no fim da ajuda e na busca sem resultado, com texto já começado ("Olá! Preciso de ajuda no Guig Music. Minha dúvida é: ") — sem nenhum dado do usuário. A ajuda orienta a não mandar senha, CPF/CNPJ, chave Pix nem contrato.
- Nada muda nos dados: mesma chave de armazenamento, contador anônimo mantido, versão de usuários vazia, sem dados de nenhuma banda.
- Cache do service worker atualizado (`guig-music-v2.3.0-ajuda-faq`) para o celular pegar a versão nova ao fechar e abrir / dar F5.

## Pacote Repertório — v2.4.0 sugerida

Pacote **acumulativo**: já leva a Ajuda e suporte (v2.3.0) e tudo dos anteriores. Publicar só este ZIP basta.

- **Mais › Repertório** (e botão nas Ações rápidas): repertórios salvos por tipo de festa (casamento, aniversário, formatura…), busca por música/cantor/repertório e filtros Favoritas/Mais pedidas.
- **Blocos do show** com tempo de cada bloco, músicas numeradas e arrastar pelo ☰ para mudar a ordem (mouse e toque); tempo total do show, total de músicas e blocos no topo.
- Cada música: nome, cantor/artista, quem canta, **tom**, ritmo, duração, observação, favorita/mais pedida.
- **Link para ouvir** (YouTube, Deezer, Spotify ou outra plataforma): play toca **dentro do app** quando a plataforma permite (trecho ou música toda depende da plataforma/conta), com botão "Abrir original", anterior/próxima.
- **MP3 anexado** do aparelho (até 30 MB por música): guardado no IndexedDB do navegador, toca inteiro até sem internet. Ocupa espaço, fica só naquele aparelho e **entra no backup** (arquivo maior; restaurar traz os MP3 de volta). Apagar todos os dados também apaga os MP3.
- **Biblioteca de músicas** para reaproveitar em outros repertórios (copia tom, link e MP3), duplicar repertório e **ligar a um evento** da agenda.
- **Enviar ao músico**: WhatsApp direto para músico/staff cadastrado com texto pronto (ordem, blocos, tom, quem canta e links, sem valores) — repertório todo, um bloco ou uma música; MP3 como arquivo pela tela Compartilhar. **PDF** com links clicáveis.
- Pergunta nova na Ajuda e suporte sobre o repertório. Mesma chave de armazenamento, contador anônimo mantido, versão de usuários vazia.
- Cache do service worker atualizado (`guig-music-v2.4.0-repertorio`).

## Pacote Busca de cifra/partitura + blocos alinhados — v2.5.0 sugerida

Pacote **acumulativo**: já leva o Repertório (v2.4.0), Ajuda e suporte e tudo dos anteriores. Publicar só este ZIP basta.

- Em cada música do repertório, botão **🔎 Buscar cifra / partitura** (no card da música e ao editar), já buscando pelo **nome e artista** preenchidos.
- Abas **Cifra · Partitura · Tablatura** com resultados para abrir no site de origem: Cifra Club, Ultimate Guitar, MuseScore, Songsterr e vídeo aula no YouTube.
- O link escolhido fica **salvo junto da música**, com tipo e **tom da cifra/partitura**; aviso quando o tom é diferente do **tom da banda** (ex.: cifra em G, banda toca em A).
- Botões **Abrir cifra/partitura/tablatura** e **Trocar** na música; remover o link salvo também é possível.
- O Guig guarda **só o link** (não copia a cifra/partitura), no aparelho e no **backup**; backup antigo continua restaurando.
- **Enviar ao músico** e **PDF** levam o link com o tom e o aviso de tom diferente, sem valores. Biblioteca e duplicar repertório copiam o link junto.
- Pergunta da Ajuda atualizada. Mesma chave de armazenamento, contador anônimo mantido, versão de usuários vazia.
- **Blocos alinhados na ordem do show**: Bloco 1, Bloco 2… um embaixo do outro, músicas numeradas dentro de cada bloco, duração alinhada à direita, tempo de cada bloco no cabeçalho e tempo total do show no topo. Botão **+ Adicionar bloco**; arrastar a música troca de bloco ou de ordem.
- Cache do service worker atualizado (`guig-music-v2.5.0-cifra-partitura-blocos`).

## Pacote Importar repertório — v2.6.0 sugerida

Pacote **acumulativo**: já leva cifra/partitura + blocos alinhados (v2.5.0) e tudo dos anteriores. Publicar só este ZIP basta.

- Em **Repertório**, botão **📥 Importar**: cole o texto do bloco de notas ou envie arquivo **TXT** ou **PDF com texto selecionável** (até 10 MB), sem digitar tudo de novo.
- O Guig reconhece **BLOCO 01, BLOCO 02…** (também "Parte"/"Set" e nome depois do número, ex.: "BLOCO 1 - Abertura"), o título do repertório e ignora data/contagem de caracteres da nota.
- **Prévia editável** antes de salvar: nome de cada bloco e músicas (uma por linha), com contagem de blocos/músicas.
- Opção **Separar músicas por "/"**: ligada, cada música da linha vira um item; desligada, a linha fica como sequência/pout-pourri.
- Linha com **"- tom G"** e/ou **duração "(3:30)"** no fim já entra com tom e duração preenchidos. Numeração e marcadores no começo da linha são removidos.
- PDF só com foto/print não tem texto para ler: o app avisa e orienta colar o texto do bloco de notas (sem OCR).
- Repertório importado entra no **backup** como os demais; backup antigo continua restaurando. Mesma chave de armazenamento, contador anônimo mantido, versão de usuários vazia.
- Cache do service worker atualizado (`guig-music-v2.6.0-importar-repertorio`).

## Correção WhatsApp normal — v2.6.1

- Todos os botões de WhatsApp (agenda, lembrete, orçamento, contrato, recibo, repertório e suporte) abrem o **WhatsApp normal** no Android, nunca o WhatsApp Business.
- Se o WhatsApp normal não estiver instalado, cai para o link comum `wa.me`. iPhone e computador seguem pelo link comum.
- Cache do service worker atualizado (`guig-music-v2.6.1-whatsapp-normal`).

## Correção WhatsApp normal + atualização forçada — v2.6.2

- O botão **Lembrete equipe** (e todos os de WhatsApp) ainda abria o WhatsApp Business no Redmi: o aparelho estava com a versão anterior em cache e o fallback `wa.me` caía no Business padrão.
- Android: intent explícito para o **WhatsApp normal** (`com.whatsapp`, ação VIEW, texto com codificação estrita); o fallback deixou de ser `wa.me` — sem o normal instalado, abre a página dele na Play Store. Nunca o Business.
- Atualização forçada: service worker registrado como `sw.js?v=2.6.2` sem cache HTTP, navegação sem cache HTTP, e a página recarrega uma vez quando a versão nova assume. Versão **v2.6.2** visível no rodapé para conferir.
- Cache do service worker atualizado (`guig-music-v2.6.2-whatsapp-normal`).

## Portfólio para contratante — v2.7.0

- **Mais › Portfólio para contratante** (e ação rápida no Início): apresentação, tipos de festa, WhatsApp para orçamento, link do Instagram e link do YouTube.
- **Enviar no WhatsApp** manda texto com informações da banda e links; **Copiar texto e links** copia para colar onde quiser.
- Vídeos do aparelho ficam salvos neste navegador, podem ser assistidos, compartilhados como arquivo e excluídos; entram no backup, que pode ficar bem maior. Sem login/nuvem, não há página pública da banda.
- Versão **v2.7.0** visível no rodapé; cache `guig-music-v2.7.0-portfolio`.

## Despesas separadas — v2.8.0

- Nova aba **Despesas** (Início › Despesas, **Mais › Despesas separadas** e **Finanças › Despesas separadas**): gastos avulsos da banda, sem ligar a nenhum show, lançados no dia em que aconteceram.
- Filtro **Dia · Mês · Ano** com total do período, gastos agrupados (por dia, ou por mês na visão do ano) e gráfico por categoria: Transporte, Equipamento, Manutenção, Divulgação, Figurino, Alimentação, Ensaio e Outros.
- Opção **Repete todo mês** para gasto fixo (ex.: aluguel do ensaio): aparece todo mês no mesmo dia, entra no saldo de cada mês; os meses futuros aparecem como **previstas** e não entra nos totais. Editar ou excluir vale para todos os meses.
- **Impacto no saldo**: Financeiro ganha o card **Despesas separadas** e o resumo Entradas dos shows − Gastos dos shows − Despesas separadas = Saldo do ano; o Saldo do Início e o relatório por mês/categoria também descontam. Despesa de show continua lançada dentro do show.
- Despesas separadas entram no **backup**; backup antigo continua restaurando. Mesma chave de armazenamento, contador anônimo mantido, versão de usuários vazia.
- Versão **v2.8.0** visível no rodapé; cache `guig-music-v2.8.0-despesas-separadas`.

## Orçamentos futuros e relatórios exportáveis — v2.9.0

- Orçamentos ganham filtro por ano (todos os anos ou ano específico, inclusive futuros como 2027), próximos primeiro e resumo com quantidade/total. Ao salvar evento/orçamento de ano futuro, agenda, financeiro, relatórios e orçamentos apontam para aquele ano.
- Relatórios ganham relatório em tela por tipo (eventos, orçamentos, financeiro, equipe e despesas), com filtro de ano/mês/status, e exportação por WhatsApp, PDF, Excel (XLS), CSV e copiar.
- Versão **v2.9.0** visível no rodapé; cache `guig-music-v2.9.0-orcamentos-relatorios`. Mesma chave de armazenamento; backup inalterado e compatível.

## Relatório por período personalizado — v2.9.1

- Relatórios ganham **data inicial e data final** e botão **Emitir relatório na tela**. Com o período preenchido, ele vale no lugar do ano/mês em todos os tipos (eventos, orçamentos, financeiro, equipe e despesas) e nos quadros por mês, por pessoa, despesas por categoria e por contratante; ano, mês e status continuam disponíveis, e o status segue filtrando.
- Exportações por WhatsApp, PDF, Excel (XLS), CSV e copiar usam o mesmo período, com o intervalo no título do relatório. Botão **Limpar período** volta para ano/mês.
- Versão **v2.9.1** visível no rodapé; cache `guig-music-v2.9.1-relatorio-periodo`. Mesma chave de armazenamento; backup inalterado e compatível.
