# Canvas Companion

Aplicativo desktop para quem estuda no Canvas LMS. Em vez de procurar prazos, enunciados e anexos em páginas separadas de cada disciplina, você sincroniza o que já pode acessar no Canvas e usa uma biblioteca local para encontrar materiais e preparar exercícios. A prática funciona sem IA. Se você habilitar um modelo, a resposta sugerida fica separada do seu trabalho para revisão. **O aplicativo não envia respostas nem altera atividades no Canvas.**

## Instalar e começar

Abra a [release mais recente](https://github.com/SamuelMatos78/canvas-companion/releases/latest) e escolha o pacote desktop em **Assets**:

| Sistema | Arquivo |
| --- | --- |
| Windows 64 bits (x64) | Instalador `Canvas-Companion-<versão>-Windows-x64.exe` |
| Linux 64 bits (x86_64) | `Canvas-Companion-<versão>-Linux-x86_64.AppImage` |

No Windows, abra o instalador. No Linux, em um terminal na pasta do download, marque o AppImage como executável e abra-o. Exemplo para a [v0.6.0](https://github.com/SamuelMatos78/canvas-companion/releases/tag/v0.6.0):

```bash
chmod +x Canvas-Companion-0.6.0-Linux-x86_64.AppImage
./Canvas-Companion-0.6.0-Linux-x86_64.AppImage
```

Os pacotes desktop já incluem o Python. Arquivos `.blockmap` e `.yml` são usados pelo atualizador; não são instaladores. O [guia de distribuição](App_for_users/README.md) descreve também os binários independentes e os instaladores baseados no código-fonte.

1. Em **Primeiros passos**, informe a URL da sua instituição no Canvas e seu token pessoal.
2. Na **Visão geral**, use **Sincronizar Canvas**. Encontre prazos em **Cursos e atividades** e anexos em **Arquivos e materiais**.
3. Em **Automações**, use **Preparar exercícios**. O app cria uma cópia local dos materiais para você trabalhar sem editar os downloads originais.
4. Acompanhe a operação em **Execuções**. Se alguns anexos falharem, a coleta continua e o painel mostra **Concluída com avisos**, em vez de esconder a falha ou descartar toda a execução.

## Como funciona

| Componente | Papel |
| --- | --- |
| [Desktop Electron](desktop/main.js) | Inicia o backend Python empacotado em uma porta local escolhida na inicialização, abre a janela e encerra o backend ao fechar. A versão empacotada consulta o GitHub Releases para oferecer atualizações. |
| [Interface](App_for_users/) e [API local](dashboard/api.py) | A interface e a CLI usam as mesmas automações e a mesma biblioteca. A interface organiza a fila em memória; o histórico de execuções fica em disco. |
| [Coletor do Canvas](canvas_integracao/resumidor/resumidor.py) | Aceita a URL de curso ou atividade usada no navegador, consulta a API paginada do Canvas e busca detalhes das atividades, inclusive o estado da entrega do aluno. Uma falha pontual de download não impede a coleta dos outros itens. |
| [Preparação de exercícios](exercitor/fazer_exerc.py) e [leitura de materiais](bibliotecario/reader.py) | Separam a prática, a geração opcional por IA e a exportação. Assim, é possível preparar a área de trabalho ou converter um resultado já salvo sem chamar o modelo. |

O limite entre **material sincronizado**, **área de prática** e **rascunho da IA** é parte do desenho do app. O preparador não sobrescreve arquivos já criados na área de prática. Projetos ZIP passam por validação de caminhos e limites de quantidade e tamanho antes da extração.

```text
<atividade>/
  ambiente_pratica/   # enunciado.md, anexos em arquivos/ e projetos ZIP extraídos quando houver
  resolucao_ia/       # saída opcional, separada da área em que você trabalha
```

A etapa de geração guarda uma resposta estruturada com texto em Markdown, que pode ser exportada para revisão sem consultar o modelo de novo. Nenhum desses formatos é enviado automaticamente.

### Dados e uso de IA

O serviço local escuta em `127.0.0.1`. Tokens e chaves são guardados no perfil do usuário, em arquivo **não criptografado**. Não compartilhe o arquivo de configuração, os arquivos `.env` ou a biblioteca sincronizada.

Ao usar um modelo remoto, a pergunta e trechos relevantes dos materiais podem ser enviados ao provedor escolhido. O assistente usa ferramentas de consulta aos dados sincronizados e exige suporte a chamadas de ferramentas no modelo e no servidor. Para manter essa etapa na sua máquina, use um endpoint local ou deixe a IA desativada. A validade de seis meses exibida para cada curso é apenas um controle local de acompanhamento; ela não altera a matrícula no Canvas.

## Usar pelo código-fonte

O ambiente abaixo usa Python 3.12, a versão usada pelo [workflow de release](.github/workflows/build-electron-releases.yml). Na raiz do repositório:

**Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python puc.py debug
.venv/bin/python puc.py serve --port 0 --no-browser
```

**Windows (PowerShell)**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe puc.py debug
.\.venv\Scripts\python.exe puc.py serve --port 0 --no-browser
```

No navegador, abra a URL local impressa por `serve`. Esse caminho serve a interface no navegador sem instalar Node.js. Para empacotar a janela Electron, veja o [guia de build](App_for_users/README.md#aplicativo-desktop-electron). OCR de PDFs digitalizados requer Poppler e Tesseract no sistema; PDFs com texto selecionável não precisam de OCR.

### Exemplos de terminal

Com o ambiente virtual ativo e uma biblioteca sincronizada:

```bash
python puc.py entregas --dias 7
python puc.py actions
python exercitor/fazer_exerc.py --prepare-only
python exercitor/fazer_exerc.py --export-existing
```

`entregas` escreve JSON com prazo, descrição, atividade e matéria. Para preparar apenas uma atividade, use `python puc.py prepare --course NOME_DA_PASTA --assignment-id ID_DA_ATIVIDADE`. Os comandos `solve`, `export` e `summarize` também aceitam filtro por matéria; `puc.py <comando> --help` mostra os filtros de cada um.

Para consultar somente metadados pelo coletor, copie [`res.env.example`](canvas_integracao/resumidor/res.env.example) para `res.env` na mesma pasta e preencha seu token. Substitua o exemplo pelo endereço do curso a que você tem acesso:

```bash
python canvas_integracao/resumidor/resumidor.py --course-url "https://sua-instituicao.instructure.com/courses/123/assignments/" --only-assignments --metadata-only
```

Sem `--course-url` ou `--course-id`, o coletor percorre os cursos ativos. Para configurar um modelo compatível na CLI, use os exemplos de [exercícios](exercitor/.env.example) e [resumos](bibliotecario/.env.example).

### Verificação local

Sem token do Canvas nem chave de IA, `puc.py debug` confere ambiente e dependências. Depois de iniciar `serve`, abra `/api/health` na URL local exibida; a API deve retornar `"ok": true`. Esses passos verificam a inicialização local, não a integração com um curso ou um provedor remoto.

Porte para Windows: [ViniciusRezendeA](https://github.com/ViniciusRezendeA).
