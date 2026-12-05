# hello-uv-monorepo

## History

### root

1. `$> uv init`

### packages

1. `$> uv init --lib python/shared`
1. `$> uv init --app python/api`
1. `$> uv init --app python/app`

### shared < api

1. `$> uv add --package api shared`
