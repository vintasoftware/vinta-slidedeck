# Release: as regras que o agente segue para montar um deck passam a morar no repositório

[Pedido de revisão #7](https://github.com/vintasoftware/vinta-slidedeck/pull/7), 2 commits.

## Resumo

Quem abria o Claude Code neste repositório e pedia uma apresentação dependia da sorte: as regras da
Vinta para montar um deck — conversar em português, montar os slides a partir dos templates prontos,
não inventar cor nem fonte, nunca usar dado real de cliente — não estavam escritas em lugar nenhum
aqui dentro. Tinham ficado para trás, na cópia antiga do projeto. Agora estão no repositório, em um
arquivo que todo agente de IA lê sozinho ao abrir a pasta.

No mesmo movimento, os guias pararam de mandar o leitor procurar arquivos que não existem mais neste
repositório. Quem seguia um desses caminhos não chegava a lugar nenhum.

- Pedir um deck neste repositório já vem com as regras da Vinta aplicadas, sem ninguém precisar
  repetir nada no pedido
- Todo link dentro dos guias leva a um arquivo que existe aqui
- O texto de abertura do README e dos guias não cita mais o projeto antigo

## Melhorias em todos os decks

- O agente começa a conversa em português e segue a sequência típica de uma proposta comercial da
  Vinta sem que você precise pedir.
- O agente não publica o deck nem mexe no GitHub por conta própria: espera você pedir.
- Nenhum guia do repositório manda mais procurar um arquivo que não está aqui.

## Como o agente monta o deck

### As regras da Vinta para um deck

**Onde ver:** `AGENTS.md`, na raiz do repositório (`CLAUDE.md` é o mesmo arquivo com outro nome, para
o Claude Code encontrar).

**Para que serve:** é o que qualquer agente de IA lê antes de mexer no repositório. Define como ele
conversa com você e como ele monta a apresentação.

**O que mudou:** o arquivo não existia. Agora ele diz que o agente fala com você em português e
escreve no repositório em inglês; que os slides saem dos templates prontos, de preferência escritos
em markdown; que cor, fonte e espaçamento só podem vir do sistema de design, nunca inventados; que
os dados dos slides são sempre fictícios e nunca dados de paciente; que cada deck vive na sua própria
cópia do template; e que o agente não publica nada nem mexe no GitHub sem você pedir. Também traz a
receita do deck do começo ao fim — escolher o template, escrever os slides, conferir no tamanho real,
entregar como link — e a sequência típica de uma proposta comercial.

**Por que é estratégico para a Vinta:** este repositório é o molde de onde sai toda apresentação da Vinta,
e cada deck é uma cópia dele. A regra escrita aqui viaja junto com cada cópia: qualquer pessoa do
time, em qualquer deck novo, recebe a mesma marca, a mesma sequência de proposta e a mesma garantia
de que nenhum dado real de cliente entra nos slides.

### As instruções de montar e publicar o deck

**Onde ver:** as skills `create-deck` e `publish-deck`, que o Claude Code usa quando você pede um
deck ou pede para publicar.

**Para que serve:** são os dois passo a passo que o agente segue para montar o deck do começo ao
fim e para entregar a apresentação como um link pronto para mandar ao cliente.

**O que mudou:** as duas diziam que tinham sido trazidas do projeto antigo. A frase saiu: ela não
ajudava quem lê e mandava procurar um projeto que não é mais o nosso.

**Por que é estratégico para a Vinta:** são as duas instruções que uma pessoa de vendas aciona para ter o
deck pronto e o link na mão; quanto menos ruído nelas, menos chance de o agente sair do caminho.

## Guias e documentação

### A página de abertura do repositório

**Onde ver:** `README.md`, a primeira tela de quem abre o repositório no GitHub.

**Para que serve:** explica em poucos minutos o que o sistema é, como começar um deck e onde ficam as
coisas.

**O que mudou:** o parágrafo de abertura descrevia o sistema passando pelo nome do projeto antigo.
Agora diz direto o que ele é. A lista de "onde ficam as coisas" ganhou a linha das regras do agente.

**Por que é estratégico para a Vinta:** é por essa página que entra quem vai criar o primeiro deck, e
também parceiros e gente de fora a quem mostramos o sistema. A abertura precisa falar do que temos
hoje, não da história de como chegamos aqui.

### Os guias de referência do sistema de design

**Onde ver:** o guia do time (`docs/team-guide.md`), o catálogo de templates
(`src/components/CATALOG.md`), as fundações visuais (`docs/foundations.md`), a anatomia do slide
(`docs/layout.md`) e os problemas conhecidos (`docs/known-issues.md`).

**Para que serve:** são as páginas que alguém de vendas ou de design abre para saber qual template
usar, que cores existem e o que já se sabe que não funciona.

**O que mudou:** vários trechos descreviam o conteúdo como "trazido do projeto antigo" e mandavam
procurar lá os detalhes — inclusive dois ponteiros para um arquivo que não existia aqui. Agora cada
um aponta para o arquivo certo deste repositório: o catálogo de templates, o guia de escrever slides
e a galeria de templates.

**Por que é estratégico para a Vinta:** quem usa o sistema sem programar aprende por esses guias. Um
caminho que não leva a lugar nenhum custa uma pergunta no Slack e um deck que atrasa.

---

Mudanças sem efeito para quem usa o repositório, fora desta nota: comentários dentro do código, da
configuração do Storybook e dos scripts, que citavam o projeto antigo.
