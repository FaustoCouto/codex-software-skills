# Codex Software Skills

Este repositório reúne instruções e skills compartilhadas do workspace Open
Delivery. As skills seguem o formato Agent Skills: cada uma fica em
`.agents/skills/<nome>/SKILL.md`, com metadados de interface opcionais em
`.agents/skills/<nome>/agents/openai.yaml`.

## Usar no Codex CLI e no Codex Cloud

O Codex CLI reconhece skills de repositório em `.agents/skills`. Para usar este
conjunto no CLI, inicie o Codex na raiz deste workspace, onde ficam
`workspace.yaml` e `.agents/skills`:

```bash
cd /caminho/para/codex-software-skills
codex
```

As skills deste repositório também podem ser usadas em tarefas do Codex Cloud
quando o repositório está incluído no checkout da tarefa. O Cloud não sincroniza
skills instaladas somente na pasta pessoal do computador. Como estas skills
consultam `workspace.yaml` e caminhos relativos a ele, o ambiente Cloud também
precisa incluir os repositórios dos projetos nos caminhos registrados no
manifesto. Nesta configuração, os projetos ficam em diretórios irmãos de
`codex-software-skills`.

Para uma demanda nos dois projetos, invoque o coordenador com os dois IDs
exatos de `workspace.yaml`:

```text
$tech-lead project_ids=[open-delivery-api,open-delivery-front]
```

O manifesto associa `dev-node` ao `open-delivery-api` e `dev-react-native` ao
`open-delivery-front`. O `tech-lead` encaminha cada implementação para a
especialização registrada, preservando o escopo completo da demanda e indicando
um `target_project_id` por projeto. Por exemplo, o handoff para a API mantém a
lista toda e define `target_project_id=open-delivery-api`:

```text
$dev-node project_ids=[open-delivery-api,open-delivery-front] target_project_id=open-delivery-api
```

Se uma tarefa do Cloud carregar somente o repositório de um projeto e não este
workspace, estas skills compartilhadas não estarão automaticamente disponíveis
naquele projeto. Para usá-las, inclua este repositório no contexto de trabalho
da tarefa e mantenha os projetos acessíveis a partir da raiz do workspace. Não
copie apenas uma pasta de skill para outro repositório sem adaptar também o
manifesto, os caminhos e as referências compartilhadas que a skill exige.

O projeto `open-delivery-front` está registrado como repositório Git próprio,
com remoto, caminhos e comandos de lint e typecheck confirmados. A skill
`dev-react-native` está vinculada a esse projeto no manifesto.

## Atualizar as skills

Edite a skill correspondente em `.agents/skills/` neste repositório. O Codex
CLI detecta alterações nas skills do repositório; se a atualização não aparecer,
reinicie a sessão. Para que o Codex Cloud use uma atualização, ela precisa estar
na revisão do repositório carregada pela tarefa. Atualizações feitas apenas no
computador local não chegam ao Cloud.

## Criar uma skill

1. Crie uma pasta com um identificador curto em kebab-case, por exemplo
   `.agents/skills/review-migrations/`.
2. Crie `SKILL.md` com frontmatter `name` e `description`. A descrição deve
   dizer quando a skill deve ser usada e delimitar seu escopo:

   ```markdown
   ---
   name: review-migrations
   description: Review database migrations for correctness and project conventions.
   ---

   # Review migrations

   Instruções objetivas do workflow...
   ```

3. Mantenha `SKILL.md` focado. Coloque material de apoio em subpastas como
   `references/`, `scripts/` ou `assets/` e referencie esses arquivos por
   caminhos relativos ao `SKILL.md`.
4. Se quiser um nome e uma descrição amigáveis na interface ou controlar a
   invocação, crie `agents/openai.yaml`, seguindo o padrão das skills existentes.
   As atuais usam `allow_implicit_invocation: false`, então devem ser chamadas
   explicitamente como `$review-migrations`.
5. Para workflows deste workspace, valide os IDs usando `workspace.yaml`; não
   invente IDs. Se a nova skill precisar de um prompt reutilizável, acrescente-o
   a `PROMPTS.md`.

Você também pode pedir ao Codex para criar um rascunho usando `$skill-creator` e
depois revisar o resultado neste repositório. Evite nomes `name` duplicados:
skills com o mesmo nome não são combinadas pelo Codex.

## Referências

- [Criar skills para ChatGPT e Codex](https://learn.chatgpt.com/docs/build-skills)
- [Ambientes do Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments)
- [Formato de skills e recursos auxiliares](https://developers.openai.com/plugins/build/skills)
