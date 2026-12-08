# galos-config

**La configuración de despliegue de GALOS-FT**, con **una rama por entorno** (ADR 0005 y 0010). Argo CD lee cada rama y despliega lo que dice en su namespace.

| Rama | Entorno | Namespace | Sincronización de Argo CD |
|---|---|---|---|
| `pre-develop` | Desarrollo | `galos-dev` | **Automática** |
| `develop` | QA | `galos-qa` | Manual (*Sync*) |
| `master` | Producción | `galos-prod` | Manual (*Sync*) |

## Qué hay

```text
base/                  lo IGUAL en los 3 entornos
  galos-auth.yaml        el servicio de token: Deployment (sondas, recursos, seguridad) + Service
  postgres.yaml          su base de laboratorio: StatefulSet + Service
entorno/               lo PROPIO de esta rama
  kustomization.yaml     namespace, versión de la imagen (sha-…) y réplicas
  valores.env            la configuración no secreta (ConfigMap)
.github/workflows/     el check «Validar manifiestos»
```

**Ver el YAML final** de un entorno: `kubectl kustomize entorno`.

## Cómo se promueve una versión

1. PR a `pre-develop` que cambia `newTag` en `entorno/kustomization.yaml` → Argo CD lo despliega solo en dev.
2. PR de `pre-develop` a `develop` → *Sync* en QA.
3. PR de `develop` a `master` → *Sync* en prod.

**⚠️ Al promover, `entorno/` no debe viajar** (namespace, réplicas, valores): revisa *Files changed* antes de fusionar.

## Lo que NO hay aquí: los secretos

La contraseña de la base, la llave de firma y el acceso a GHCR **no están en git**. Los crea `galos-gitops/k8s/crear-secretos.sh` en cada namespace, y en la fase 4 los traerá Vault. El check falla si alguien añade un `Secret`.

**El porqué completo:** `galos-bitacora/fases/03-kubernetes-y-argocd.md`.
