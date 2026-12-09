# Brand OS

[English](README.md) · **Português**

Um sistema de 26 skills para agentes de IA que leva uma marca, ou um app, do zero ao lançamento. Cada skill termina dizendo o próximo passo e a próxima skill, para o trabalho não virar um monte de peças soltas, e todas compartilham um método para fugir da resposta média.

> **Estado: versão inicial (0.1.0).** As skills foram escritas e revisadas, mas ainda não passaram por teste em projetos reais nem por comparação cega com a resposta sem skill. Trate como rascunho de trabalho e conte o que falhar.

## Como funciona

- **Documento-fonte.** Um arquivo por projeto, com 18 seções, guarda o que foi decidido. Toda skill lê as seções de que precisa e devolve um bloco pronto para colar. A conversa não é a fonte: a próxima começa em branco.
- **Próximo passo, sempre.** Toda resposta fecha com uma ação concreta e com a skill seguinte.
- **Três medidas.** Rápida, padrão e profunda. Diga a medida no pedido.
- **Testes, não listas.** Listas de clichê envelhecem. O sistema usa testes que não envelhecem: troca de nome (um concorrente assinaria isto?), sem logo (dá para reconhecer a marca?), só aqui (a ideia caberia em outro produto?).
- **Nada inventado.** O que falta vira `LACUNA`, nunca número, depoimento ou medição de mentira.
- **Premissa não é estilo.** De uma referência se leva o motivo da decisão, nunca a aparência.

## As skills

### Processo (18)

| Fase | Skills | Passa quando |
|---|---|---|
| 0 · Base | `brand-compass`, `project-scan` | O Documento-fonte existe |
| 1 · Descoberta | `market-scan`, `user-research`, `brand-strategy` | O posicionamento não serviria a um concorrente |
| 2 · Identidade | `naming`, `verbal-identity`, `visual-identity` | Nome checado e direção visual escolhida |
| 3 · Produto | `product-architecture`, `feature-shaper`, `design-system-builder`, `screen-composer`, `design-critic` | Telas com todos os estados, criticadas e testadas |
| 4 · Presença | `digital-presence`, `content-system` | Vitrines prontas e cadência sustentável |
| 5 · Lançamento | `launch-plan`, `brand-audit` | Ativação mensurável, sem desvio crítico |
| Qualquer fase | `reference-lens` | |

### Apoio (8)

| Skill | Para quê |
|---|---|
| `project-interview` | Entrevista, uma pergunta por vez, que diz em que momento o projeto está e o que fazer agora |
| `hig-consultant` | O olhar das diretrizes da Apple, sem copiar o visual da Apple |
| `material-consultant` | O olhar do Material Design 3, para Android |
| `web-consultant` | Revisão de código de interface web pelas diretrizes da Vercel |
| `writing-lens` | Sete perfis de escrita por mecanismo, sem imitar a voz de ninguém |
| `brand-guardian` | Empacota a sua marca numa skill própria |
| `copy-composer` | Escreve e edita páginas, anúncios, e-mails e títulos |
| `no-slop` | Tira o genérico de um texto ou de uma interface |

## Por onde começar

- **Do zero:** peça à `brand-compass` para começar um projeto.
- **Projeto já em desenvolvimento:** rode a `project-scan` dentro do repositório e leve o raio-x para a `brand-compass`.
- **Não sabe onde está:** peça à `project-interview` uma entrevista e diga quanto tempo tem.
- **Só uma dúvida:** `design-critic` para uma tela, `feature-shaper` para uma ideia de feature, `no-slop` para um texto.

## Idiomas

O repositório tem duas árvores com as mesmas skills: [`pt-BR/`](pt-BR) e [`en/`](en). A portuguesa é a fonte; a inglesa é tradução. Se divergirem, vale a portuguesa.

Há quatro "idiomas" em jogo, e só dois mudam o conteúdo:

| Camada | Muda o conteúdo? |
|---|---|
| Idioma das instruções (a árvore que você instala) | Não. Muda quem consegue ler e revisar. |
| Idioma da conversa | Não. A skill responde na língua de quem pergunta. |
| Idioma de trabalho da marca (a língua em que as peças são publicadas) | Sim: sinais de texto genérico, convenções de escrita, fonética de nomes. |
| Mercado (o país em que a marca opera) | Sim: registro de marca, canais, formatos. |

O que depende do idioma de trabalho fica em arquivos de referência dentro da skill (`references/language-pt-BR.md`, `references/language-en.md`), e o que depende do país, em `references/market-BR.md`. Hoje há pacotes para português do Brasil e inglês, e para o mercado brasileiro, em `no-slop`, `copy-composer`, `verbal-identity` e `naming`. A `brand-compass` pergunta o idioma de trabalho e o país uma vez e registra na seção 1 do Documento-fonte.

## Instalação

Instale uma das árvores, não as duas.

**Claude Code**

Rode no terminal:

```bash
claude plugin marketplace add DanielrCardoso/brand-os && claude plugin install brand-os-pt-br@brand-os
```

Para as instruções em inglês, troque o final por `brand-os@brand-os`. Depois, reinicie o Claude Code.

**Codex**

Rode no terminal:

```bash
d=$(mktemp -d) && curl -fsSL https://github.com/DanielrCardoso/brand-os/archive/refs/tags/v0.1.0.tar.gz | tar -xz -C "$d" && mkdir -p ~/.agents/skills && cp -R "$d/brand-os-0.1.0/pt-BR/skills/." ~/.agents/skills/
```

Para as instruções em inglês, troque `pt-BR/skills` por `en/skills`. Depois, reinicie o Codex.

**App do Claude (web ou desktop)**

Compacte a pasta de cada skill e envie nas configurações de skills. As skills com pasta `references/` precisam ir com ela.

## O que estas skills não fazem

- **Não trazem ferramentas.** Não há scripts de auditoria de logo, medição de sites nem detecção automática de problemas. Para isso, veja as recomendações abaixo.
- **Não garantem números de plataforma.** Os dos consultores (Apple, Android, lojas) foram conferidos de memória e mudam: cada consultor manda confirmar na documentação atual.
- **Não substituem pessoas reais.** A `user-research` planeja e sintetiza; quem entrevista é você.
- **Não dão parecer jurídico.** Registro de marca, termos e privacidade pedem um profissional.
- **A lista de sinais de texto genérico em português** é adaptação nossa de fontes em inglês, ainda sem validação em textos reais.

## Segurança

- **Só texto.** O repositório tem apenas texto: arquivos Markdown, três manifestos em JSON e a licença. Não há scripts, executáveis nem ganchos de instalação.
- **O que as skills pedem ao agente.** Algumas leem arquivos do seu projeto (`project-scan`, `web-consultant`) ou usam busca na web quando ela existe (`market-scan`, `naming`). As que leem código não o alteram: a `project-scan` é só leitura e proíbe copiar chaves, senhas e dados pessoais, e a `web-consultant` só corrige se você pedir.
- **Instale uma versão marcada.** Uma skill é um conjunto de instruções que o agente segue, daqui ou de qualquer outro lugar: leia o que instalar e prefira uma versão publicada ao ramo principal. O comando do Codex acima já instala a versão publicada, a v0.1.0.
- **Achou um problema?** Abra uma issue no repositório.

## Bases e recomendações

O Brand OS foi construído tendo outras skills abertas como base: lemos, comparamos e reescrevemos o método com as nossas palavras. Recomendamos usar essas skills diretamente, cada uma no que faz melhor, conforme o seu fluxo de trabalho:

| Se o seu fluxo pede | Use |
|---|---|
| Refinar uma interface no dia a dia, com detector automático e captura de tela | [Impeccable](https://github.com/pbakaus/impeccable) |
| Executar identidade, logo, sistema e site com um agente de código | [design-skills](https://github.com/zstvns/design-skills) |
| Marketing além da marca: conversão, busca, anúncios, preço | [marketingskills](https://github.com/coreyhaines31/marketingskills) |
| Limpar texto em inglês com um catálogo testado de padrões | [Humanizer](https://github.com/blader/humanizer) |
| Auditar e limpar uma interface já implementada, arquivo por arquivo | [ui-design](https://github.com/mblode/agent-skills) |
| Produzir um logo com auditoria de SVG e exportação de variantes | [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) |
| Nomes com checagem de disponibilidade | [brand-skills](https://github.com/cofoundy/brand-skills) |
| Revisar código de interface web | [web-design-guidelines](https://github.com/vercel-labs/agent-skills) |
| Textos de interface: botões, erros, telas vazias | [ux-writing](https://github.com/humbleteam/ux-writing) |
| Construir interfaces com o visual da Apple, em código | [apple-hig-designer](https://github.com/axiaoge2/apple-hig-designer) |

A lista completa das bases, com licenças e o que veio de cada uma, está em [`NOTICE.md`](NOTICE.md).

## Licença

[MIT](LICENSE). As bases mantêm as próprias licenças.
