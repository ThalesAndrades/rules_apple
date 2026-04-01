# rules_apple — Claude Code Context

## O que é este repositório

`rules_apple` é um conjunto de regras Bazel para empacotamento de aplicações Apple (iOS, macOS, tvOS, watchOS, visionOS). Mantido pela comunidade, originalmente do Google. Repositório canônico: `bazelbuild/rules_apple`.

Responsabilidades principais:
- Criação de `.app` bundles e `.ipa` packages
- Gerenciamento de frameworks (dynamic, static, XCFramework)
- Compilação de recursos (storyboards, Core Data, ML models, plists)
- Code signing e provisioning profiles
- Suporte a testes (XCTest, UI tests, runners)

## Estrutura de diretórios

```
apple/           # API pública: regras por plataforma (ios.bzl, macos.bzl, etc.)
apple/internal/  # Implementação interna (~259 arquivos .bzl)
  aspects/       # Análise de dependências (recursos, frameworks, Swift)
  partials/      # Componentes modulares de bundling
  resource_actions/ # Compilação de recursos (actool, ibtool, plisttool, etc.)
  testing/       # Lógica de test bundles e runners
  utils/         # Utilitários (dylib, file ops, defines)
doc/             # 33 arquivos markdown de documentação da API
examples/        # Projetos exemplo por plataforma
test/            # Testes de integração (shell scripts + Starlark)
tools/           # 19+ ferramentas internas (codesigningtool, plisttool, etc.)
```

## Arquitetura

- **API pública** → `apple/*.bzl` (ex: `ios.bzl`, `macos.bzl`)
- **Providers** → `apple/providers.bzl` — contratos de dados entre regras
- **Partials** → `apple/internal/partials/` — componentes reutilizáveis de bundling
- **Ferramentas** → `tools/` — binários usados em tempo de build

Padrão de nomenclatura: `apple/internal/<categoria>/<funcionalidade>.bzl`

## Dependências principais (MODULE.bazel)

| Dependência | Versão |
|---|---|
| apple_support | 2.2.0 |
| rules_swift | 3.5.0 |
| rules_cc | 0.2.17 |
| bazel_skylib | 1.8.2 |
| Bazel mínimo | 8.0.0 |

## Comandos essenciais

```bash
# Formatar todos os arquivos BUILD e .bzl
buildifier -r .

# Verificar linting
buildifier --lint=warn -r .

# Rodar testes (apenas targets de test)
bazel test //...

# Build de um exemplo específico
bazel build //examples/ios/...

# Ver dependências de uma rule
bazel query 'deps(//apple:ios.bzl)'

# Gerar documentação (via stardoc)
bazel build //doc:all
```

## Convenções de código (.bzl)

- Arquivos formatados com **buildifier** (obrigatório no CI)
- Funções privadas prefixadas com `_` (ex: `_create_bundle_partial`)
- Providers seguem padrão `Apple<Platform><Type>BundleInfo`
- Separação clara entre API pública (`apple/`) e interna (`apple/internal/`)
- Cada partial tem responsabilidade única e bem definida

## Workflow de contribuição

1. Fork + branch feature
2. Implementar mudança (sempre com `buildifier`)
3. Adicionar/atualizar testes em `test/`
4. Atualizar documentação em `doc/` se mudança for pública
5. PR para `main` — requer revisão de maintainer
6. **CLA obrigatório** em https://cla.developers.google.com/

## Cherry-picks do upstream (Google)

```bash
# Ver commits upstream não integrados
git log main..upstream

# Cherry-pick com rastreabilidade
git cherry-pick -x <SHA>

# Comentar no commit upstream após PR ser mergeado
```

## Release process

Ordem obrigatória: `apple_support` → `rules_swift` → `rules_apple`

Verificar antes de release:
- Cherry-picks em dia
- PRs críticos mergeados
- Testado em projeto não-trivial

## Habilidades para trabalhar neste repo

### Adicionar nova rule a uma plataforma

1. Definir o provider em `apple/providers.bzl`
2. Criar implementação em `apple/internal/<platform>/`
3. Criar os partials necessários em `apple/internal/partials/`
4. Expor a rule em `apple/<platform>.bzl`
5. Adicionar documentação em `doc/rules-<platform>.md`
6. Criar testes em `test/<platform>_<rule>_test.sh`

### Adicionar novo recurso de compilação

1. Implementar ação em `apple/internal/resource_actions/<tipo>.bzl`
2. Registrar no processador de recursos
3. Atualizar `apple/resources.bzl` se necessário
4. Testar com `test/ios_application_resources_test.sh`

### Debug de bundling

- Usar `bazel build --sandbox_debug` para inspecionar ações
- Ferramentas em `tools/` podem ser invocadas diretamente para debug
- Checar partials em `apple/internal/partials/` para ver o que está sendo incluído

## Maintainers atuais

@aaronsky, @adincebic, @brentleyjones, @keith, @luispadron, @mattrobmattrob

Contato para se tornar maintainer: keithbsmiley@gmail.com
