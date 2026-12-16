---
name: nova-extensao
description: Adiciona uma nova skill ou um novo plugin ao repositorio Leslitoo/Claudio. Use quando o usuario pedir para criar, adicionar ou publicar uma extensao, skill ou plugin do Claude nesse repositorio.
---

# Adicionar uma extensao ao Leslitoo/Claudio

O repositorio `Leslitoo/Claudio` e um marketplace de plugins. O catalogo fica em
`.claude-plugin/marketplace.json` e cada plugin fica em `plugins/<nome>/`.

## Nova skill (caso mais comum)

1. Crie `plugins/leslitoo-skills/skills/<nome-da-skill>/SKILL.md`. O nome usa
   letras minusculas, numeros e hifens.
2. Comece o arquivo com o cabecalho:

   ```
   ---
   name: <nome-da-skill>
   description: <o que a skill faz e quando deve ser usada, em uma frase>
   ---
   ```

   A `description` decide quando a skill e acionada, entao diga o gatilho com
   clareza.
3. Escreva as instrucoes abaixo do cabecalho. Arquivos de apoio (modelos,
   scripts) ficam na mesma pasta da skill.
4. Aumente o `version` em `plugins/leslitoo-skills/.claude-plugin/plugin.json`
   para que quem ja instalou receba a atualizacao.

## Novo plugin completo

Use um plugin separado quando a extensao tiver mais do que skills (comandos,
agentes, hooks ou conectores MCP) ou tratar de um assunto proprio.

1. Crie `plugins/<nome-do-plugin>/.claude-plugin/plugin.json` com `name`,
   `description` e `version`.
2. Ponha os componentes na raiz do plugin: `skills/`, `commands/`, `agents/`,
   `hooks/hooks.json`, `.mcp.json`.
3. Acrescente uma entrada em `plugins` no `.claude-plugin/marketplace.json`,
   com o mesmo `name` do `plugin.json` e `"source": "./plugins/<nome-do-plugin>"`.

## Antes de enviar

1. Rode `claude plugin validate .` na raiz do repositorio e corrija os erros.
2. Mostre ao usuario o que sera enviado e so faca commit e push depois da
   confirmacao dele: o repositorio e publico.
3. Nunca coloque senhas, tokens ou dados pessoais nos arquivos.
