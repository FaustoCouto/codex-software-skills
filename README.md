# Codex Software Skills

Este repositório reúne as instruções e skills compartilhadas do workspace Open
Delivery. As skills seguem o formato Agent Skills e exigem os IDs de projeto
definidos em workspace.yaml.

## Layout das skills

O diretório .agents/skills é a fonte usada localmente pelo Codex CLI. O pacote
plugins/codex-software-skills/skills espelha essas skills para distribuição como
plugin. Mantenha as duas árvores sincronizadas.

React Native Web é uma plataforma coberta pelo prompt dev-react-native quando o
projeto usa react-native-web. Não existe uma skill separada para React Native
Web.

## Usar no Codex CLI e no Codex Cloud

O Codex CLI reconhece skills de repositório em .agents/skills. Para usar este
conjunto, inicie o Codex na raiz do workspace, onde ficam workspace.yaml e
.agents/skills:

    cd /caminho/para/codex-software-skills
    codex

As skills também podem ser usadas em tarefas do Codex Cloud quando o repositório
está incluído no checkout. O Cloud não sincroniza skills instaladas apenas na
pasta pessoal. Como estas skills consultam workspace.yaml e caminhos relativos,
inclua no checkout os repositórios dos projetos registrados no manifesto.

Para uma demanda nos dois projetos Open Delivery, use os IDs exatos de
workspace.yaml:

    $tech-lead project_ids=[open-delivery-api,open-delivery-front]

O manifesto associa dev-nodejs ao open-delivery-api e dev-react-native ao
open-delivery-front. A skill dev-react-native cobre iOS e Android e também
tarefas web quando o projeto usa react-native-web. O tech-lead escolhe a skill
especializada registrada para cada alvo e preserva a lista completa de
project_ids nos handoffs. Um handoff de implementação para a API mantém a lista
original e informa o target_project_id:

    $dev-nodejs project_ids=[open-delivery-api,open-delivery-front] target_project_id=open-delivery-api

Se uma tarefa do Cloud carregar apenas o repositório de um projeto, inclua este
workspace no contexto para que as skills compartilhadas e workspace.yaml
estejam disponíveis. Não copie uma pasta de skill isoladamente sem adaptar
também o manifesto, os caminhos e as referências compartilhadas.

## Atualizar as skills

Edite primeiro a skill correspondente em .agents/skills. Mantenha a cópia em
plugins/codex-software-skills/skills sincronizada para que o Codex CLI e o
plugin usem as mesmas instruções. O CLI detecta alterações nas skills do
repositório; reinicie a sessão se a atualização não aparecer. Para o Cloud usar
uma atualização, ela precisa estar na revisão carregada pela tarefa.

## Criar uma skill

1. Crie uma pasta com um nome curto em kebab-case dentro de .agents/skills.
2. Crie SKILL.md com frontmatter name e description. A descrição deve dizer
   quando a skill se aplica e delimitar o escopo.
3. Mantenha o arquivo de instruções focado. Coloque referências, scripts ou
   assets em subpastas quando forem úteis e referencie-os por caminhos relativos.
4. Use agents/openai.yaml para metadados de interface ou política de invocação,
   seguindo o padrão das skills existentes.
5. Valide project_ids usando workspace.yaml. Se a skill precisar de um prompt
   reutilizável, acrescente-o a PROMPTS.md.

Você também pode pedir ao Codex para rascunhar uma skill usando skill-creator e
revisar o resultado neste repositório. Evite nomes duplicados: skills com o
mesmo name não são combinadas pelo Codex.

## Referências

- [Criar skills para ChatGPT e Codex](https://learn.chatgpt.com/docs/build-skills)
- [Ambientes do Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments)
- [Formato de skills e recursos auxiliares](https://developers.openai.com/plugins/build/skills)
