# my-skills

Coleção de skills do Claude Code, adaptadas para uso geral, sem depender de um projeto específico. Cada skill é uma pasta com um `SKILL.md`.

## Skills

| Skill | O que faz | Por que usar |
| --- | --- | --- |
| humanizer | Reescreve ou revisa texto para que deixe de soar escrito por máquina, sem mudar o que ele diz. Funciona em qualquer idioma. | Serve a qualquer texto (PR, commit, doc, mensagem), sem depender de projeto, e mantém todas as afirmações do original. Condensada a cerca de 9 KB, então custa pouco contexto quando é carregada. |
| code-simplification | Simplifica código para ficar mais claro, sem mudar o comportamento. Não serve para caçar bugs nem para reescritas. | Não assume linguagem, framework nem comando de teste. Tem limite claro (comportamento igual, nada de reescrita), o que evita o diff grande que ninguém quer revisar. Cerca de 3,6 KB. |
| verification-planning | Planeja como uma mudança será provada antes de implementá-la, com um caminho de evidência específico do projeto. | Obriga a decidir a prova antes de codar, então "funciona" deixa de ser opinião. Sem nomes de agentes nem de ferramentas, vale para qualquer stack. Cerca de 3,7 KB. |
| agent-browser | Controla um navegador pelo shell com a CLI agent-browser (Chrome via CDP, snapshots da árvore de acessibilidade, refs de elementos). | Trabalha com snapshots de texto e refs curtos (`@eN`) em vez de imagem da tela, o que tende a gastar menos token que um navegador dirigido por screenshot. Não medi essa diferença. É só um ponteiro para a CLI, que traz as instruções da versão instalada, então não envelhece nem acopla a skill a um projeto. |
| post-refactor | Varredura de código limpo depois de um refactor ou de vários PRs mergeados: regressões, código morto, helpers duplicados, valores mágicos, docs desatualizadas e testes faltando ou instáveis. | Olha só o que acabou de entrar, com um intervalo estreito, e não repete a revisão pré-merge. Sem comandos de uma stack específica, então roda em qualquer repositório. Cerca de 4,5 KB. |

## Instalação

Copie ou crie um symlink de cada pasta para `~/.claude/skills`:

```sh
git clone git@github.com:josebispo/my-skills.git
cd my-skills

# copiar
cp -R humanizer code-simplification verification-planning agent-browser post-refactor ~/.claude/skills/

# ou symlink
for d in humanizer code-simplification verification-planning agent-browser post-refactor; do
  ln -s "$PWD/$d" ~/.claude/skills/$d
done
```

## Origem

* humanizer é condensado de blader/humanizer 3.0.0 (MIT, Siqi Chen). Veja `humanizer/LICENSE`.
* code-simplification vem da skill simplify de Addy Osmani (agent-skills), via akitaonrails/my-skills.
* verification-planning, post-refactor e agent-browser são adaptações de akitaonrails/my-skills.

Todas são adaptações para contexto agnóstico. A licença dos repositórios de origem, exceto a do humanizer, não foi verificada.
