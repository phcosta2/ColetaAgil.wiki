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

No próprio repositório do projeto, na aba Wiki, cada página corresponderá a uma entrega solicitada nas disciplinas de Engenharia de Software (ES) e Gestão de Projetos (GP). A sigla ao final do nome da página indicará a disciplina à qual a entrega se refere.

- [Home](https://github.com/phcosta2/ColetaAgil/wiki): Introdução ao nosso projeto 
- [Canva (GP)](https://github.com/phcosta2/ColetaAgil/wiki/Canva) : Entrega 1 - CANVAS de Projeto - Data: 20 fev. 2025
- [Manual de Configuração (GP)](https://github.com/phcosta2/ColetaAgil/wiki/Manual-de-Configura%C3%A7%C3%A3o): Entrega 2 - Plano de Gestão de Configuração de Software - GCS - Data: 7 abr. 2025
- [Planejamento de Projetos (GP)](https://github.com/phcosta2/ColetaAgil/wiki/Planejamento-de-Projeto): Entrega 3 - Planejamento de Projeto - Data: 7 abr. 2025
- [Modelagem de Software Orientada a Serviços (SW)](https://github.com/phcosta2/ColetaAgil/wiki/Modelagem-de-Software-Orientada-a-Servi%C3%A7os): Entrega 4 - Engenharia de Software Orientada a Serviços - Fase de Modelagem - Data: 21 mar. 2025

**Estrutura de Pastas do Projeto (Documentação):**

Na página inicial, cada alteração relacionada a imagens e fluxos será organizada em pastas por entrega. Cada pasta conterá os artefatos nomeados conforme sua versão.

- `Entrega 1 (GP)/` - Contém os artefatos de cada versão do canva alterada até o presente momento.
- `Entrega 3 (GP)/` - Contém os artefatos de cada versão do planejamento de projeto alterada até o presente momento.
- `Entrega 4 (SW)/` - Contém os artefatos de cada versão de engenharia de software orientada a serviços alterada até o presente momento.
- `README.md:` Contém uma breve descrição da finalidade deste repositório.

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
