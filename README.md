# my-skills

Coleção de skills do Claude Code, adaptadas para uso geral, sem depender de um projeto específico. Cada skill é uma pasta com um `SKILL.md`.

## Skills

| Skill | O que faz |
| --- | --- |
| humanizer | Reescreve ou revisa texto para que deixe de soar escrito por máquina, sem mudar o que ele diz. Funciona em qualquer idioma. |
| code-simplification | Simplifica código para ficar mais claro, sem mudar o comportamento. Não serve para caçar bugs nem para reescritas. |
| verification-planning | Planeja como uma mudança será provada antes de implementá-la, com um caminho de evidência específico do projeto. |
| agent-browser | Controla um navegador pelo shell com a CLI agent-browser (Chrome via CDP, snapshots da árvore de acessibilidade, refs de elementos). |
| post-refactor | Varredura de código limpo depois de um refactor ou de vários PRs mergeados: regressões, código morto, helpers duplicados, valores mágicos, docs desatualizadas e testes faltando ou instáveis. |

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
