<div align="center">
  <img src="assets/domi-logo-512.png" alt="DOMI" width="84" />
  <h1>Guía rápida de instalación — DOMI</h1>
  <p>Instala DOMI en menos de un minuto en Windows, macOS o Linux.</p>
</div>

---

## Enlace oficial de descarga
Descarga siempre la versión más reciente desde aquí:
👉 **[Descargar última versión de DOMI](https://github.com/giantucchi-org/giantucchi-agent-desk-instaladores/releases/latest)**

---

## 1. Windows 10 y Windows 11
1. Descarga el archivo **`giantucchi-agent-desk-win32-x64-setup-*.exe`**.
2. Ábrelo y sigue el asistente (no necesitas permisos de administrador).
3. Abre **DOMI** desde tu Menú Inicio o Escritorio e ingresa con tu cuenta de **Giantucchi.com**.

*(También puedes usar la versión portable `.exe` si no deseas instalarlo).*

---

## 2. macOS (Apple Silicon e Intel)
1. Descarga **`giantucchi-agent-desk-darwin-arm64-*.tar.gz`** (Mac M1/M2/M3/M4) o **`darwin-x64`** (Mac Intel).
2. Haz doble clic para descomprimirlo.
3. Abre **giantucchi-agent-desk** e inicia sesión con tu cuenta de **Giantucchi.com**.

---

## 3. Linux
1. Descarga **`giantucchi-agent-desk-linux-x64-*.tar.gz`**.
2. Extrae e instala en tu carpeta local:
   ```bash
   tar -xzf giantucchi-agent-desk-linux-x64-*.tar.gz
   mkdir -p ~/.local/bin
   install -m 755 giantucchi-agent-desk ~/.local/bin/giantucchi-agent-desk
   ~/.local/bin/giantucchi-agent-desk install-integration
   ```
3. Abre **DOMI** desde tu menú de aplicaciones o escribiendo `giantucchi-agent-desk`.

---

## Actualizaciones automáticas
Cada vez que publiquemos mejoras, **DOMI** te avisará dentro de la aplicación para que puedas descargar e instalar la nueva versión con un solo clic.

<p align="center">
  <sub>© 2026 Giantucchi. Todos los derechos reservados.</sub>
</p>
