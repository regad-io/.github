<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img alt="regadio" src="logo-light.svg" height="96">
  </picture>
</p>

# regadio

**Event-driven replication between S3-compatible storages.**
When an object lands in a watched folder or a webhook fires, regadio copies it to your destinations: AWS S3, GCS, Backblaze B2, Hetzner, MinIO, Cloudflare R2, Wasabi, RunPod… No intermediate instance, no polling.

- **regadio**: a single Go binary, configured with YAML or managed remotely.
- **acequia**: the control plane. Configuration, node health, history and file sync status in one place.
- **rgdctl**: the command line to enroll nodes and manage your fleet.
- Your data never goes through regad.io: objects move from node to storage.

🌐 [regad.io](https://regad.io)

---

**Replicación por eventos entre storages compatibles con S3.**
Cuando un objeto llega a una carpeta vigilada o a un webhook, regadio lo copia a tus destinos: AWS S3, GCS, Backblaze B2, Hetzner, MinIO, Cloudflare R2, Wasabi, RunPod… Sin instancia intermedia y sin polling.

- **regadio**: un solo binario Go, con configuración YAML o administrado de forma remota.
- **acequia**: el control plane. Configuración, estado de nodos, historial y sincronización de archivos en un solo lugar.
- **rgdctl**: la línea de comandos para enrolar nodos y administrar tu flota.
- Tus datos nunca pasan por regad.io: los objetos van de nodo a storage.
