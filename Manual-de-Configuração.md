# Manual de Configuração (1.0.0)

***


## 1. Itens de configuração (IC's) do seu projeto

1. **Código fonte** (todos os arquivos de código do projeto).<br>
2. **Documentação** (como documentos técnicos, guias de uso , README.md, CHANGELOG, WIKI).<br>
3. **Scripts** (scripts de automação, build ou de teste (exemplo: .gitingore, tasks.json, MAKEFILE.md)).<br>
4. **Arquivos de configuração** (arquivos que definem parâmetros de ambientes(exemplo: .env, config.yaml, MAKEFILE.md).<br>
5. **Dependências externas** (como arquivos package.json e libs externas (exemplo: mbedtls)).<br>
6. **Artefatos de build** (arquivos gerados após o processo de build, (exemplo: .jar, .exe, .bin, .elf)).<br>

## 2. Diretrizes para Identificação dos IC's do Projeto
**Produto**:

1. **Abas**: Cada projeto possui uma aba correspondente ao conteúdo solicitado na entrega das matérias. Por exemplo: na "Entrega 3 - Planejamento de Projetos", haverá a página "Planejamento de Projetos".
2. **Conteúdo**: Dentro de cada aba, encontram-se os conteúdos solicitados, de acordo com a descrição da atividade correspondente à entrega.


**Código:**

1. **Prefixo/Sufixo de Identificação**: Utilizar diretórios para inclusão de um certo tipo de arquivos (exemplo: docs/, src/, filesys/)<br>
2. **Branches no Git**: Ultilizar nraches para desenvolvimento de novas features, correções ou melhorias, depois serão emrgeadas na branch principal (main) <br>
3. **Tags no Git**: Utilizar tags para identificar versões importantes, alterando seu MAJOR,MINOR e PATCH segundo a documentação do [semver](https://semver.org/lang/pt-BR/)<br>

## 3. Regras para Organização dos IC's no Repositório do Projeto

**Estrutura de Pastas do Produto:**

No próprio repositório do projeto na aba wiki, cada página será referente a cada entrega solicitada nas matérias de Engenharia de Software e Gestão de Projetos

- [Home](https://github.com/phcosta2/ColetaAgil/wiki): Introdução ao nosso projeto 
- [Canvas](https://github.com/ThePlano/PixGuard/wiki/Canvas) : Entrega 1 - CANVAS de Projeto - Data: 20 fev. 2025
- [Manual de Configuração](https://github.com/ThePlano/PixGuard/wiki/Manual-de-Configura%C3%A7%C3%A3o): Entrega 2 - Plano de Gestão de Configuração de Software - GCS - Data: 7 abr. 2025
- [Planejamento de Projetos](https://github.com/ThePlano/PixGuard/wiki/Planejamento-de-Projetos): Entrega 3 - Planejamento de Projeto - Data: 7 abr. 2025
- [Modelagem de Software Orientada a Serviços](https://github.com/ThePlano/PixGuard/wiki/Modelagem-de-Software-Orientada-a-Servi%C3%A7os): Entrega 4 - Engenharia de Software Orientada a Serviços - Fase de Modelagem - Data: 21 mar. 2025

**Estrutura de Pastas do Projeto (Código):**

- `src/` - Contém o código-fonte do projeto.
- `docs/` - Contém a documentação do projeto.
- `build/` - Contém artefatos gerados no processo de build.
- `config/` - Contém arquivos de configuração do projeto.
- `CHANGELOG.md:` Contém as alterações de cada versão de forma resumida com base no documento [keepachangelog](https://keepachangelog.com/en/1.1.0/)
- `README.md:` Cada repositório deve conter um arquivo README.md com instruções claras de como configurar, rodar e contribuir no projeto.

## 4. Regras para Controle de Mudanças e Versionamento dos IC's

**Versionamento Semântico (SemVer)**: Usar a convenção de versionamento semântico (major.minor.patch) assim como constado na documentação do [semver](https://semver.org/lang/pt-BR/)<br>
**Commit, Pull e Pull/Merge Requests**:
1. Todo commit deve conter mensagens do que foi realizado sendo claras e descritivas.
2. Pull requests podem ser feitos a qualquer momento para compartilhar um código, porém caso ele seja integrado na branch principal, ou deprecado ele deve ser removido para manter a árvore de alterações limpas.
3. Pull/Merge Requests podem ser aprovados apenas após a conclusão de um pipeline e revisado por um desenvolvedor especialista

**Versionamento Documental**: Adotar a convenção de versionamento semântico (major.minor.patch) ao lado do header da página, onde:

- Major: Trocando quando é necessário realizar remodelações de estrutura de texto (alteração no fluxo)
- Minor: Trocando quando é necessário  incrementar o fluxo do documento, sem perder seu sentido anterior.
- Patch: Trocando quando é necessário realizar correções de escrita, como erros gramaticais, ortográficos ou de digitação.
