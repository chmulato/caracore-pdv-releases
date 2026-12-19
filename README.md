# CaraCore-PDV - Loja e Releases

**Versão atual = corte `v4.1.0`, publicada em 19/12/2026** — release de infraestrutura da linha v4, com instalador `.msi` e ZIP portátil para Windows x64 e `.tar.gz` para Linux x64; notas em `docs/release-notes/v4.1.0.md`. O lançamento oficial da linha foi a `v4.0.0`, em 08/11/2026. A `v3.2.12-free` é a versão anterior, com manutenção de transição encerrada em 08/11/2026; a prévia `v4.0.0-candidato-20261031` (31/10/2026) e as `v4.0.0-rc6`/`rc5` ficam no histórico.

**Publicação de 15/10/2026:** corretiva de HTTP 405 e estorno/cancelamento, fonte `hotfix/3.2.12-free` commit `72ace488aed4ee91001c60cf40a3934ddfe8faf1`. 19/19 testes focados Java 25/H2 e CRC/estrutura dos ZIPs aprovados; hashes dos cinco assets remotos conferidos. Suíte completa, smoke portátil SQLite/health/navegador, execução Linux/macOS e homologação operacional completa seguem pendentes. Publicação estável/Latest autorizada explicitamente com essas ressalvas; não significa homologação completa. A 3.2.8 permanece no histórico. [Notas da corretiva](docs/wiki-release-v3-2-12-free.html).

Não misture pasta nem data. Canais independentes.

Canal público de vitrine, documentação e distribuição do **CaraCore-PDV** para pequenas operações de balcão e varejo local. Mensagem central: **quando a internet cai, o caixa não pode parar**.

---

## Produto

O CaraCore-PDV foi desenhado para lojistas que precisam de:

- venda em balcão com operação local e previsível;
- continuidade de atendimento mesmo com internet instável;
- recibo digital e economia com bobinas/impressoras;
- controle básico de produtos, operadores, estoque e vendas;
- leitura simples do caixa e do fechamento do dia;
- recibo sem valor fiscal; emissão fiscal permanece em desenvolvimento;
- trilha de evolução para Premium depois que o básico estiver validado.

Este repositório não deve ser lido como catálogo de promessa ampla. A leitura correta da oferta pública atual é:

- desktop local (Windows, Linux e macOS) com SQLite;
- Free: venda no navegador, sem PIX integrado e sem NF-e/NFC-e;
- Premium com suporte prioritário; PIX integrado e emissão fiscal são módulos do Plano Pro na v4.2.0 (roadmap), não disponíveis na v4.1.0 publicada, cada um ativado pela credencial do próprio provedor, com meta em 24/03/2027;
- validação de aderência para pequena loja antes de expansão.

Não tratar como promessa pública vigente neste README:

- TEF dedicado;
- voucher integrado;
- SAT, MFE ou appliance fiscal legado como cobertura ampla;
- ERP completo como mensagem central da oferta;
- integrações específicas sem homologação e validação comercial prévia.

A matriz de desenvolvimento fica no repositório **caracore-pdv**. Este repositório, **caracore-pdv-releases**, é a loja pública: GitHub Pages, releases, wikis de versão e materiais de apoio.

---

## Status das versões

| Campo | Valor |
| ----- | ----- |
| Versão atual (download da loja) | `v4.1.0` — publicada em 19/12/2026 · canal `pdv-v4` · Windows x64 (.msi e ZIP) e Linux x64 (.tar.gz) |
| Versão anterior | `v3.2.12-free` (Free / balcão) · manutenção de transição encerrada em 08/11/2026 |
| Histórico | `v4.0.0` (lançamento oficial, 08/11/2026), prévia `v4.0.0-candidato-20261031` (31/10/2026, **não é o download da loja**) e RC6/RC5 — permanecem publicadas |
| Publicação da versão anterior | 15/10/2026 |
| Launcher Free | `iniciar-pdv.bat` (hífen) · navegador em `http://localhost:8080/login` |
| Banco Free | `%APPDATA%\caracore\` (Windows) · `~/.caracore/` (Linux/macOS) |
| Requisito Free | Java 25+ ([Temurin 25](https://adoptium.net/)) |
| Release | <https://github.com/chmulato/caracore-pdv-releases/releases/tag/v3.2.12-free> |
| Loja | <https://pdv.caracore.com.br/download.html> |

### Artefatos v3.2.12-free

| Artefato | Plataforma | SHA256 |
| -------- | ---------- | ------ |
| `caracore-pdv-v3.2.12-free-windows-x64.zip` | Windows 10/11 x64 | `6d7a50b0acf2a05620a090eebdd48f049a1dd5599ccb6c40c419c38145f7c0e2` |
| `caracore-pdv-v3.2.12-free-linux-x64.zip` / `caracore-pdv-v3.2.12-free-macos-x64.zip` | Linux x64 / macOS Intel x64: mesmo pacote Java portátil (123.561.524 bytes), requer JDK 25 instalado | `795a396318da61d1bd45dcfe816879d2184706f1c7849f1cd2ad98baa99fd9c1` |

### Prévia pública v4.0.0-candidato-20261031 — build de 31/10/2026, not store download

| Artefato | Plataforma | SHA256 |
| -------- | ---------- | ------ |
| `CaraCore-PDV-4.0.0-qute-portable-windows-x64.zip` (178.317.680 bytes) | Windows x64 | `0c2003b0f99a75328f7ebe632fc20b07cb5834a3f75b6f0e97ccfb7aef83434d` |
| `CaraCore-PDV-4.0.0-qute-portable-SHA256SUMS.txt` | sidecar do ZIP | conferido no pacote (289 entradas; manifesto com 6 entradas) |
| Launcher | `iniciar_pdv.bat` (underscore) | Edge em modo aplicativo |
| Banco | só `./data/caracore-pdv.db` | Não abre `%APPDATA%\caracore\` |
| Requisitos | Windows 10/11 x64 e Microsoft Edge; Java 25 incluído no ZIP | Ciclo manual completo do roteiro ainda pendente |

Notas e download: <https://pdv.caracore.com.br/download.html#pre-release-v4> · registro: <https://pdv.caracore.com.br/release-notes/v4.0.0-candidato-c343890.md> · roteiro: <https://pdv.caracore.com.br/homologacao-v4.html>.

O ZIP é unsigned; o hash detecta alterações, mas não autentica a identidade do publicador. Não desative SmartScreen, Defender nem antivírus. A homologação manual completa no Edge e com leitor físico ainda não foi concluída; a publicação foi autorizada com essa ressalva. T032 e a matriz M01–M11 foram medidos em `ff400efd`, não neste pacote; o SCA segue não medido e o cenário "banco 3.2.12 migrado" continua bloqueado. O download principal da loja é o corte v4.1.0; o Free 3.2.12 fica no histórico como versão anterior.

A `v4.0.0-rc6` (`0c00b24b33b3c365fd1f24ec173bfa4e35bedf1946b2df4151035250780d5325`) e a `v4.0.0-rc5` (`d45d12d9fbf6e3923f69ddbbf6173ef2128be0341e30e75f038b7dc1f3ab6f81`) ficam no histórico.

### Histórico técnico — v4.0.0-rc3

RC3 permanece arquivada e foi substituída pela RC4. O hash de seu artefato histórico é `51f46120dac04dfbbe7fbfb6d442d4f79717327940452b043cc8ec65b9bcd4f3`; não o reutilize para a RC4.

### Histórico técnico — v4.0.0-rc2

| Artefato | Plataforma | SHA256 |
| -------- | ---------- | ------ |
| `caracore-pdv-4.0.0-rc2-qute-portable.zip` | Windows · Linux · macOS | `5e5d55b6d376c7f1d6ce91a9fb9a73f6d606289af27b508adf2d9eb2cdcd955d` |
| Launcher | `iniciar_pdv.bat` (underscore) | Edge em modo aplicativo |
| Banco | só `./data/caracore-pdv.db` | Não abre `%APPDATA%\caracore\` |
| Reqs históricos | Consulte a documentação incluída no pacote arquivado | |

### Outra linha — Rust v0.1.4

A tag `v0.1.4` (MSI/EXE/ZIP) é o piloto Rust em <https://pdv-rust.caracore.com.br/>. Não é o Free desta loja.

---

## Atualização operacional - 13/09/2026

- `v3.2.12-free` é a versão anterior e segue sendo a indicada para operar: caixa redesenhado, leitura de quantidade/código, descontos com auditoria e recibo com subtotal/desconto; porta 8080, `/login`, Java 25+.
- Sem PIX integrado e sem NF-e/NFC-e no Free. Pagamentos: dinheiro, débito, crédito e outros — “outros” não é PIX integrado.
- `v3.2.5-free` rebaixada a histórico imediato (shell com menu lateral e seed opcional).
- `v3.2.4-free` / `v3.2.3-free` / `v3.2.2-free` permanecem históricas.
- Pipeline CI/CD (`release-free.yml`) atualizado para `java-version: '25'` (Temurin 25).
- `v3.1.2-free` permanece referência histórica na trilha de versões da loja.
- `v3.0.10` permanece como referência histórica da série 3.x anterior à degustação Free.

---

## Linhas de versão

### Linha atual: `java_25`

A vitrine em `docs/` segue a trilha Java 25 da matriz, com SQLite local e soberania localhost. O PDV v4 está publicada na `v4.1.0` (19/12/2026); a prévia pública de 31/10/2026 (`v4.0.0-candidato-20261031`, Quarkus + Qute, commit `c343890`, 178.317.680 bytes, SHA-256 registrado acima) fica no histórico e não substitui a versão anterior. A versão anterior é a tag `v3.2.12-free`, com manutenção de transição encerrada em 08/11/2026. O Gate E recusou o corte do GA em 29/10/2026 e a rota aprovada é uma `rc7` curta seguida de GA em data escrita; nenhuma tag `rc7` foi publicada. 08/11/2026 encerra a manutenção da 3.2.12 e não é a data de GA da v4.

Notas da versão anterior: <https://pdv.caracore.com.br/wiki-release-v3-2-12-free.html>

Lista de versões: <https://pdv.caracore.com.br/versoes.html>

Documentação de produto: <https://wiki.caracore.com.br/projeto-pdv.html>

### Linhas anteriores

Tags antigas permanecem no GitHub Releases. A documentação de produto vive em `wiki.caracore.com.br`. A linha Spring + Electron WAR da branch `master` é só referência histórica.

---

## Degustação Free e planos

A loja comunica a **Versão de Degustação (Free)** como teste real, com até **100 vendas por mês** para validar o fluxo principal da pequena operação. O objetivo da Free é provar aderência de caixa, operação local, clareza fiscal e entendimento do escopo atual.

O plano Premium deve ser lido como ampliação segura depois da prova do básico, com mais estrutura operacional, suporte prioritário e evolução comercial compatível com a necessidade real da loja.

Qualquer narrativa de automação futura, integrações externas específicas ou contingência avançada deve passar primeiro por validação técnica, homologação e enquadramento comercial antes de entrar como promessa pública.

Download e onboarding:

<https://pdv.caracore.com.br/download.html>

---

## Estrutura do repositório

| Caminho | Conteúdo |
| ------- | -------- |
| `README.md` | Visão institucional e operacional deste repositório |
| `docs/` | Portal da loja em GitHub Pages |
| `docs/index.html` | Landing page comercial |
| `docs/download.html` | Página de download da Degustação Free (Windows, Linux e macOS) |
| `docs/pwa.html` | PWA da vitrine (não é o caixa) |
| `docs/tecnologia.html` | Soluções e pilares técnicos |
| `docs/versoes.html` | Versão atual (v4.1.0), lançamento oficial v4.0.0, versão anterior (3.2.12-free) e histórico |
| `docs/wiki-release-v3-2-12-free.html` | Notas da versão anterior Free |
| `docs/wiki-release-v3-2-7-free.html` | Notas históricas da 3.2.7-free |
| `docs/wiki-release-v3-2-6-free.html` | Notas históricas da 3.2.6-free |
| `docs/wiki-release-v4-0-0-rc6.html` | Notas e SHA-256 históricos da RC6 (não é a prévia atual) |
| `docs/wiki-release-v3-2-5-free.html` | Notas históricas da 3.2.5-free |
| `docs/wiki-release-v4-0-0-rc5.html` | Notas e SHA-256 históricos da RC5 |
| `docs/wiki-release-v4-0-0-rc3.html` | Notas e hash histórico da RC3 |
| `docs/wiki-release-v4-0-0-rc2.html` | Notas históricas da RC2 |
| `docs/wiki-release-v3-2-3-free.html` | Notas históricas da 3.2.3-free |
| `docs/wiki-release-v3-2-2-free.html` | Notas históricas da 3.2.2-free |
| `docs/leia-me/` | Texto canônico do LEIA-ME dos ZIPs |
| `docs/release-notes/` | Corpos das releases no GitHub |
| `docs/wiki*.html` | Redirects para o wiki central ou para Versões |
| `docs/installers/` | Espelho opcional de instaladores no mesmo domínio da loja |
| `.github/workflows/` | Workflows de validação e publicação |

---

## Portal da loja (GitHub Pages)

O portal está publicado em <https://pdv.caracore.com.br/> via GitHub Pages, usando a pasta `/docs`.

Páginas principais:

- Loja: <https://pdv.caracore.com.br/>
- Download: <https://pdv.caracore.com.br/download.html>
- PWA da loja: <https://pdv.caracore.com.br/pwa.html>
- Soluções: <https://pdv.caracore.com.br/tecnologia.html>
- Versões: <https://pdv.caracore.com.br/versoes.html>
- Wiki do produto: <https://wiki.caracore.com.br/projeto-pdv.html>
- Guia fiscal: <https://wiki.caracore.com.br/pdv/wiki-fiscal.html>
- Consultoria: <https://pdv.caracore.com.br/consultoria.html>
- Canal de feedback: <https://pdv.caracore.com.br/canal-feedback.html>

Para ativar o GitHub Pages em um fork ou repositório novo: Settings -> Pages -> Deploy from a branch -> branch principal -> `/docs`.

---

## Qualidade de entrega

Este repositório pode validar instaladores e assets publicados por GitHub Actions. A política de release prioriza:

- assets públicos baixáveis sem autenticação pelo cliente final;
- SHA256 documentado por release;
- página de download apontando para a tag pública `v3.2.12-free` (Windows, Linux e macOS);
- wikis de release preservando contexto técnico e orientação de atualização;
- operação Windows com foco em previsibilidade no balcão;
- coerência entre promessa pública, escopo real e evidência documental;
- linguagem comercial honesta para pequena loja, sem sobrepromessa de integrações não homologadas.

---

## Ecossistema Cara Core

| Papel | Repositório / Endereço |
| ----- | ---------------------- |
| Oficina (código-fonte) | `caracore-pdv` |
| Loja (vitrine e releases) | `caracore-pdv-releases` (este repositório) |
| Loja pública | <https://pdv.caracore.com.br/> |
| Matriz institucional | <https://www.caracore.com.br/> |

---

**Cara Core Informática** - CNPJ 23.969.028/0001-37

## Licença

Este repositório segue licenciamento proprietário institucional da Cara Core Informática. Consulte [LICENSE](LICENSE).
