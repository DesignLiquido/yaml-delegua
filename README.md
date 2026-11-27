# yaml-delegua

Conversão entre valores de Delégua e YAML, escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`yaml`).

Por ser escrito só em Delégua, o mesmo código serve ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)) e às demais realizações. A interface segue a do pacote npm [`@designliquido/delegua-yaml`](https://github.com/DesignLiquido/delegua-yaml), que o delegua-node usa para `importar ... de "yaml"`.

## Uso

```delegua
importar tudo como yaml de "yaml"

var dados = yaml.yamlParaDicionario("openapi: 3.0.0\nservers:\n  - url: 'https://api.designliquido.com.br'")
escreva(dados["servers"][0]["url"])     // https://api.designliquido.com.br

escreva(yaml.objetoDeleguaParaYaml({ "a": 1, "lista": ["x", "y"] }))
// a: 1
// lista:
//   - 'x'
//   - 'y'
```

## Funções

| Função | Descrição |
|---|---|
| `yamlParaDicionario(conteudoYaml)` | Texto YAML para valor de Delégua (normalmente um dicionário). Lança erro se o YAML for inválido. |
| `objetoDeleguaParaYaml(objeto)` | Valor de Delégua para texto YAML, terminado em quebra de linha. |
| `lerYaml(caminho)` | Lê e converte um arquivo YAML (função adicional, usa o pacote `arquivos`). |
| `escreverYaml(caminho, objeto)` | Grava um valor como YAML em um arquivo (função adicional). |

### Leitura

YAML 1.2 com o esquema core, como o pacote [`yaml`](https://www.npmjs.com/package/yaml) do npm usado pelo delegua-yaml:

- mapas e sequências em bloco e em fluxo (`[1, 2]`, `{a: 1}`), inclusive em várias linhas;
- escalares simples (com continuação em várias linhas), entre aspas simples (`''`) e duplas (escapes `\n`, `\t`, `\"`, `\\`, `\xXX`, `\uXXXX`, `\UXXXXXXXX`...);
- escalares em bloco `|` e `>`, com os indicadores de corte `-` e `+` e de indentação;
- comentários, âncoras (`&nome`) e referências (`*nome`), etiquetas `!!str`, `!!int` e `!!float`;
- diretivas (`%YAML`) e marcadores de documento (`---`, `...`); só o primeiro documento é lido.

Tipos: mapa → dicionário, sequência → vetor, `null`/`~`/vazio → `nulo`, `true`/`false` → lógico, inteiros (decimais, `0x`, `0o`) e reais (com expoente, `.inf`, `.nan`) → número; o resto → texto. Como no pacote `yaml` do npm (YAML 1.2), `<<` é uma chave comum, sem mesclagem.

A leitura foi comparada com o pacote `yaml` do npm em 38 arquivos YAML reais (fluxos do GitHub Actions e configurações), com resultado idêntico no `deldel` e no delegua-node.

### Escrita

Como o delegua-yaml (pacote `yaml` do npm com chaves simples e textos entre aspas simples): textos entre aspas simples (`'it''s'`; quebras de linha dobradas), chaves sem aspas quando possível (senão entre aspas duplas), `null`, `true`/`false`, `.nan`, `.inf`; sequências dentro de mapas indentadas com 2 espaços; coleções vazias como `[]` e `{}`.

## Diferenças em relação ao delegua-yaml

- Textos longos não são quebrados em 80 colunas; o YAML gerado é equivalente.
- Textos com espaço junto a uma quebra de linha são escritos entre aspas duplas com `\n`, sem o escape `\ ` do pacote `yaml`; o valor é o mesmo.
- Números fracionários são escritos com a precisão do `texto(número)` da realização (no `deldel`, 6 algarismos significativos).
- No delegua-node, um dicionário com a chave `"valor"` devolvido por uma função é desembrulhado pelo interpretador (defeito do delegua-node), o que afeta documentos cuja raiz tem a chave `valor`.

## Testes

```sh
deldel testar testes        # ou: delegua testar
```

Os testes usam o pacote [`testes`](https://github.com/DesignLiquido/testes-delegua); para o `deldel`, instale-o (ou ligue-o) em `pacotes/llvm/testes`.
