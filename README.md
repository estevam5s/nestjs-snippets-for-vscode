<p align="center">
  <img src="icon.png" alt="Logo NestJS Snippets" width="128">
</p>

<h1 align="center">NestJS Snippets</h1>

<p align="center">Atalhos para NestJS, Express, GraphQL, Prisma, Sequelize, RxJS e React.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-snippets-for-vscode"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.1.1-0078D4"></a>
  <a href="https://github.com/estevam5s/nestjs-snippets-for-vscode/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/nestjs-snippets-for-vscode/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.30.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-snippets-for-vscode">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.nestjs-snippets-for-vscode">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/nestjs-snippets-for-vscode/issues">Problemas</a>
</p>

Um único pacote para o projeto inteiro: controladores, serviços, módulos e testes do NestJS, rotas do Express, esquemas do Prisma e do Sequelize, GraphQL, RxJS, ES7 e React.

## Índice

- [Em números](#em-números)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Atalhos](#atalhos)
- [Como funciona](#como-funciona)
- [Exemplo](#exemplo)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Problemas comuns](#problemas-comuns)
- [Perguntas frequentes](#perguntas-frequentes)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Outras extensões do autor](#outras-extensões-do-autor)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Em números

| | |
|---|---|
| Atalhos de código | 310 |
| Linguagens dos atalhos | JavaScript, JavaScript React |
| Bibliotecas de terceiros | nenhuma |
| Roda código no editor | não, só arquivos de dados |
| VS Code mínimo | 1.30.0 |
| Versão | 0.1.1 |

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **Pratics NestJS snippets for VS Code editor + ExpressJS snippets** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.nestjs-snippets-for-vscode
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/nestjs-snippets-for-vscode/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.nestjs-snippets-for-vscode) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra um arquivo em JavaScript ou JavaScript React.
2. Digite um prefixo da lista, por exemplo `nsctl`.
3. Aperte `Tab` ou `Enter` para inserir e `Tab` de novo para pular entre os campos.

## Atalhos

São **310 atalhos**. Abaixo, os primeiros de cada grupo; a lista inteira está em [docs/ATALHOS.md](docs/ATALHOS.md).

### Principais

45 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `nsctl` | Nestjs Controller |
| `nssql` | Nestjs Sequelize Database Provider |
| `nssqlpr` | Nestjs Sequelize Provider |
| `nstst` | Nestjs Unit Test |
| `nsmg` | Nestjs Mongoose Interface |
| `nsmssvc` | Nestjs Mongoose Service |
| `nsrp` | Nestjs Repository |
| `nsent` | Nestjs Entity |

### Express

4 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `exctl` | Express Controller |
| `exmdl` | Express Model |
| `exrte` | Express Route |
| `exsrv` | Express Service |

### Graph ql

6 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `query` | GraphQL Query |
| `mutation` | GraphQL Mutation |
| `subscription` | GraphQL Subscription |
| `fragment` | GraphQL Fragment |
| `type` | GraphQL Type |
| `interface` | GraphQL Interface |

### Prisma

13 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `prisma` | Prisma Model |
| `prisma-field` | Prisma Field |
| `prisma-table` | Prisma Table |
| `prisma-string` | Prisma String |
| `prisma-int` | Prisma Int |
| `prisma-float` | Prisma Float |
| `prisma-boolean` | Prisma Boolean |
| `prisma-datetime` | Prisma DateTime |

### Sequelize

3 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `mdl` | Defines a Sequelize model |
| `assoc` | Defines a Sequelize association |
| `dt` | Sets Sequelize data type |

### Es7

175 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `exptp` | exportType |
| `expint` | exportInterface |
| `tsrcc` | Creates a React component class with ES7 module system and TypeScript interfaces |
| `tsrce` | Creates a React component class with ES7 module system and TypeScript interfaces |
| `tsrfce` | Creates a React Functional Component with ES7 module system and TypeScript interface |
| `tsrfc` | Creates a React Functional Component with ES7 module system and TypeScript interface |
| `tsrafce` | Creates a React Arrow Function Component with ES7 module system and TypeScript interface |
| `tsrafc` | Creates a React Arrow Function Component with ES7 module system and TypeScript interface |

### Rx js

4 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `Observable.from` | from(ish: ObservableInput&lt;T>, scheduler: Scheduler): Observable&lt;T> Creates an Observable from an Array, an array-like object, a Promise, an iter |
| `Observable.of` | of(values: ...T, scheduler: Scheduler): Observable&lt;T> Creates an Observable that emits some values you specify as arguments, immediately one after  |
| `Observable.fromEvent` | fromEvent(target: EventTargetLike, eventName: string, options: EventListenerOptions, selector: SelectorMethodSignature&lt;T>): Observable&lt;T>  Creat |
| `Observable.create` | create(subscribe: function(subscriber: Subscriber): TeardownLogic): Observable Creates a new Observable that will execute the specified function when  |

### React javascript

60 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `imp` | import |
| `imd` | importDestructing |
| `imr` | Import react |
| `ipt` | Import PropTypes |
| `com` | Comment Block |
| `clg` | consoleLog |
| `rcc` | reactClassComponent |
| `rncc` | reactNativeClassComponent |

### Exemplo

`nsent` vira:

```js
import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

@Entity()
export class  {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column()
  age: number;

  @Column()
  breed: string;
}
```

## Como funciona

Não há código rodando: o próprio VS Code lê os arquivos JSON e mostra os atalhos. Por isso a extensão não deixa o editor mais lento.

```mermaid
flowchart LR
  A[Você digita o prefixo] --> B[VS Code procura nos atalhos]
  B --> C[Lista de sugestões]
  C -->|Tab ou Enter| D[Código inserido]
  D -->|Tab| E[Próximo campo]
```

## Exemplo

Digite `Observable.from` e aperte `Tab`:

```javascript
Observable.from(object)
.map(v => v)
.filter(v => true)
.subscribe(
  v => { console.log( v) },
  e => { console.log( e ) },
  () => { console.log('complete') }
);
```

## Estrutura do repositório

```text
nestjs-snippets-for-vscode/
├── .github/               integração e publicação (2 arquivos)
├── docs/                  documentação completa (2 arquivos)
├── scripts/               conferência antes de publicar (1 arquivo)
├── src/                   código da extensão (8 arquivos)
├── CHANGELOG.md           o que mudou em cada versão
└── package.json           manifesto: nome, versão e o que a extensão oferece
```

## Problemas comuns

| O que acontece | O que fazer |
|---|---|
| O atalho não aparece | Confira a linguagem do arquivo no canto de baixo do editor. Os atalhos valem para JavaScript, JavaScript React. Se a lista não abrir, aperte `Ctrl+Espaço`. |
| `Tab` não insere | Ative `"editor.tabCompletion": "on"` nas configurações. |
| Outro atalho aparece antes | Use `"editor.snippetSuggestions": "top"` para pôr os atalhos no alto da lista. |

## Perguntas frequentes

**Ela coleta algum dado?**

Não. A extensão não tem código, só arquivos que o VS Code lê.

**Posso mudar um atalho?**

Sim. Na paleta, **Snippets: Configurar Snippets** cria os seus. Se achar que a mudança serve para todos, abra uma issue.

**Funciona no Cursor, Windsurf ou VSCodium?**

Esses editores usam outra loja. Baixe o `.vsix` nas [releases](https://github.com/estevam5s/nestjs-snippets-for-vscode/releases) e use **Instalar do VSIX**. Não é testada neles.

**Como atualizo?**

O VS Code atualiza sozinho. Para forçar, abra a extensão no painel e clique em **Atualizar**.

**Como removo?**

`code --uninstall-extension EstevamSouza.nestjs-snippets-for-vscode`

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/nestjs-snippets-for-vscode.git
cd nestjs-snippets-for-vscode
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension nestjs-snippets-for-vscode-0.1.1.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.1.1 && git push origin v0.1.1`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Outras extensões do autor

| Grupo | Extensões |
|---|---|
| Atalhos de código | [Fastify Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode) · [Apollo Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets) · [Ultimate Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets) · [CodeCraft C/C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.codecraftcplusplussnippets) · [C and C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode) · [Emoji Programming Languages Badges](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.emoji-programming-languages-badges) |
| Temas e ícones | [The Best Themes for Programmers](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-themes-for-programmers) · [NestJS Full Color Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-codes-vscode-theme) · [Slick Icon Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.slick-icon-theme) · [PyTrack Themes](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-themes) |
| Python | [Python Project API](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.generate-python-project) · [Python Project Creator API Master](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pp-ai-api) · [PyTrack para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack) · [PyTrack Autocomplete](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-autocomplete) |
| Pacotes | [Nest Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nest-essentials) · [Pack Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pack-extension-essentials) · [Node.js Full Pack](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nodejs-full-pack) |
| Ferramentas | [Algorithm Complexity Analyzer Pro](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.algorithm-complexity-analyzer-pro) · [Emoji Commits](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-commited-for-vscode) · [TypeScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-ts-docstrings) · [JavaScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-js-docstrings) · [Barreira ._](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.barreira-appledouble) · [DataForge para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.dataforge-language) |

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/nestjs-snippets-for-vscode/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

MIT, como declarado no `package.json`.
