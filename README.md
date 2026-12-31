# renovate-config
Renovate GitHub-hosted Presets

Use as follows:
```
{
  "extends": [
    "github>komapper/renovate-config"
  ]
}
```

## Update policy

| Update | Pull request | Merge |
| --- | --- | --- |
| Minor, patch | 7 days after the release | Automatic if the checks pass |
| Major | 7 days after the release | Manual |
| Digest of the same version | 7 days after the release | Manual |
| Security fix | Immediately | Manual |
| Java versions and Docker images | 7 days after the release, or immediately if the release date is unknown | Manual |

The 7 days reduce the risk of adopting a compromised release: most of them are found and removed within a few days.

Renovate does not check the release dates in the weekly lock file maintenance, which also updates the transitive
dependencies. A repository with a lock file must set the same waiting period in its package manager:

- npm (11.10 or later): `min-release-age=7` in `.npmrc`, next to each `package-lock.json`
- uv: `exclude-newer = "7 days"` under `[tool.uv]` in `pyproject.toml`
