# galos-config

**La configuración de despliegue de GALOS-FT**, con **una rama por entorno** (ADR 0005, 0010 y 0013). Argo CD lee cada rama y despliega lo que dice en su namespace.

| Rama | Entorno | Carpeta que lee Argo CD | Namespace | Sincronización |
|---|---|---|---|---|
| `pre-develop` | Desarrollo | `entornos/dev` | `galos-dev` | **Automática** |
| `develop` | QA | `entornos/qa` | `galos-qa` | Manual (*Sync*) |
| `master` | Producción | `entornos/prod` | `galos-prod` | Manual (*Sync*) |

## Qué hay

**Las tres ramas tienen los mismos archivos.** Lo único que cambia entre ellas es lo que se está promoviendo (ADR 0013).

```text
base/                    lo IGUAL en los 3 entornos
  kustomization.yaml       qué archivos y QUÉ VERSIÓN DE LA IMAGEN (sha-…): lo que se promueve
  galos-auth.yaml          el servicio de token: Deployment (sondas, recursos, seguridad) + Service
  postgres.yaml            su base de laboratorio: StatefulSet + Service
entornos/                lo PROPIO de cada entorno, en todas las ramas
  dev/  qa/  prod/
    kustomization.yaml     namespace y réplicas
    valores.env            la configuración no secreta (ConfigMap): emisor del token, logs…
.github/workflows/       el check «Validar manifiestos» (arma y revisa los 3 entornos)
```

**Ver el YAML final** de un entorno: `kubectl kustomize entornos/qa`.

## Cómo se promueve una versión

1. **Dev:** un PR a `pre-develop` que cambia `newTag` en `base/kustomization.yaml` → Argo CD lo despliega solo en dev.
2. **QA:** un PR de `pre-develop` a `develop` → *Sync* de `galos-auth-qa` en Argo CD.
3. **Prod:** un PR de `develop` a `master` → *Sync* de `galos-auth-prod`.

Fusiona siempre con **Create a merge commit** (no *Squash*): así git recuerda qué se promovió y el siguiente PR solo lleva lo nuevo.

**Si el PR sale `BEHIND`** (pasa en cada promoción: el *merge commit* de la anterior está en el destino y no en el origen), **no** pulses **Update branch**: escribiría en una rama protegida y falla con `HTTP 422`. Haz un **PR de retro-fusión**, que no cambia ningún archivo (ADR 0013):

```bash
git fetch && git switch -c retro-master-a-develop origin/develop
git merge --no-edit origin/master && git diff --stat origin/develop HEAD   # vacío
git push -u origin retro-master-a-develop
gh pr create --base develop --head retro-master-a-develop --title "Retro-fusión: master a develop"
```

**Cambiar un valor de un entorno** (por ejemplo, la duración del token en prod): se cambia `entornos/prod/valores.env` en un PR a `pre-develop` y se promueve igual. Dev no cambia, porque Argo CD de dev solo lee `entornos/dev`.

## Lo que NO hay aquí: los secretos

La contraseña de la base, la llave de firma y el acceso a GHCR **no están en git**: están en **Vault** (fase 4). Aquí solo está **dónde** está cada uno: `entornos/<entorno>/vault.yaml`, que lee el Vault Secrets Operator para escribir los Secrets en cada namespace. El servicio entra en la base con un **usuario temporal** (`galos-auth-db-app`), que Vault crea y borra. El check falla si alguien añade un `Secret`.

**El porqué completo:** `galos-bitacora/fases/03-kubernetes-y-argocd.md`, `galos-bitacora/fases/04-vault.md`, `galos-bitacora/decisiones/0014-vault-y-secretos-dinamicos.md` y `galos-bitacora/decisiones/0013-los-tres-entornos-en-todas-las-ramas.md`.
