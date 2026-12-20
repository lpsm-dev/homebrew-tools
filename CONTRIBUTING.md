# Contribuir com o tap

A [fórmula do Loli](formula/loli.rb) é gerada pelo GoReleaser. Mudanças permanentes na geração devem partir da configuração do projeto de origem. Revise o resultado gerado antes de propor a atualização do tap.

## Validação local

Use Git e Ruby para revisar o arquivo sem baixar o executável.

```sh
ruby -c formula/loli.rb
git diff --check
```

Espere `Syntax OK` e nenhuma ocorrência de espaços inválidos. O teste de sintaxe não baixa artefatos.

Para executar `task check`, instale Task, Python 3, Ruby e actionlint. Para usar os [hooks locais](.lefthook/README.md), instale também Lefthook, Gitleaks, Commitizen (`cz`) e yamllint. Preserve os hooks pessoais antes de executar `task hooks` uma vez por clone. Use `task staged` para verificar as alterações preparadas antes do commit.

## Conferência da release

Compare cada combinação de sistema e arquitetura com os artefatos publicados. Confira o nome do arquivo, o binário instalado e o SHA-256. Use `shasum -a 256 ARQUIVO` no macOS ou `sha256sum ARQUIVO` no Linux. Em caso de divergência, interrompa a instalação e verifique a origem.

No PR, descreva a plataforma testada. Em volumes que distinguem maiúsculas de minúsculas, o diretório `formula/` não corresponde a `Formula/`. Nesse caso, informe o resultado da validação com Ruby. Nos demais, inclua também o resultado de `brew info lpsm-dev/tools/loli` após adicionar o tap. Inclua a [instalação completa](README.md#instalação) apenas nas plataformas em que foi possível executá-la.

## Antes de abrir o PR

Crie uma branch a partir de `main`. Use um título no formato `docs: descreve a validação local` e explique o comportamento esperado, o que mudou e como reproduzir o teste. Identifique o que ficou sem validação. Revise `git diff --cached` antes do commit.

Para relatar uma vulnerabilidade, use o canal privado de segurança do repositório, se disponível. Caso contrário, peça um canal privado ao responsável. Remova dados pessoais e credenciais das evidências.
