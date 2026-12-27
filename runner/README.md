# Runner na VPS

Roda os jobs Linux do GitHub Actions na VPS, sem gastar a cota de minutos. Windows e macOS
continuam no GitHub.

## Como funciona

Um par de containers por repositório, no projeto `ci-runner` do Dokploy
([`compose.yml`](compose.yml)):

- **`docker-<repo>`**: Docker interno, rootless e sem `--privileged`, onde os jobs rodam. O
  disco dele é um volume próprio, esvaziado a cada reinício. Reinicia depois de cada job.
- **`ctl-<repo>`**: pede ao GitHub uma credencial de uso único e sobe o runner. É o único que
  conhece o token do GitHub.

Um repositório roda um job de cada vez; os outros esperam na fila.

**Só para repositórios privados.** Num público, o pull request de um estranho rodaria código
na VPS.

## Instalação (uma vez)

1. **Perfil AppArmor**, na VPS, como root. O Ubuntu bloqueia por padrão os namespaces de
   usuário de que o Docker rootless precisa; o perfil libera só para estes containers. Salve
   [`ci-rootless.apparmor`](ci-rootless.apparmor) em `/etc/apparmor.d/ci-rootless` e carregue:

   ```bash
   apparmor_parser -r /etc/apparmor.d/ci-rootless
   ```

2. **Token do GitHub:** *Settings → Developer settings → Fine-grained tokens*, com acesso só
   aos repositórios do runner e a permissão de repositório **Administration: Read and write**,
   que a API de runners exige. Ela também permite mudar configurações e apagar esses
   repositórios: não reaproveite o token e dê validade a ele.
3. **Dokploy**, serviço `runner` do projeto `ci-runner`, aba Environment: `GITHUB_PAT=<token>`.
   Depois, Deploy.
4. **Repositório do app:** *Settings → Secrets and variables → Actions → Variables*,
   `CI_RUNNER` = `vps`.

Para voltar ao GitHub, apague a variável `CI_RUNNER`. Jobs já na fila não mudam de lugar:
cancele e rode de novo.

| Variável no Dokploy | Padrão | Descrição |
|---|---|---|
| `GITHUB_PAT` | vazio | Sem ele, nada é registrado no GitHub |
| `CI_CPUS` | `2` | Núcleos por repositório |
| `CI_MEMORY` | `5g` | Memória por repositório |
| `CI_MIN_FREE_GB` | `10` | Com menos espaço livre que isso na VPS, o job é interrompido e o runner não pega outro |

## Outro repositório

No `compose.yml`, copie o par `docker-family-lists` / `ctl-family-lists` e os dois volumes,
troque o nome e o `REPO`, e inclua o repositório no token. Nos workflows dele:

```yaml
runs-on: ${{ vars.CI_RUNNER == 'vps' && fromJSON('["self-hosted", "vps"]') || 'ubuntu-latest' }}
```

## Limites

- Actions que sobem containers privilegiados falham (o `setup-buildx-action` precisa de
  `driver: docker`, como no `build-push-deploy.yml`).
- Os jobs têm saída para a internet e alcançam portas que a VPS exponha à rede do Docker.
