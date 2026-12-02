# Seguridad

Keyme guarda contraseñas, tarjetas y documentos, así que tomamos en serio
cualquier falla de seguridad. El diseño completo está en
[docs/security.md](docs/security.md).

## Reportar una vulnerabilidad

**No abras un issue público.** Repórtala por el
[reporte privado de GitHub](https://github.com/Abdiel130/Keyme/security/advisories/new),
que solo ve el mantenedor.

Incluye la versión (*Ajustes › App* o `GET /api/v1/status`), el navegador y
sistema, los pasos para reproducirlo y el impacto que ves. No publiques detalles
explotables hasta que haya una corrección. Recibirás respuesta en un plazo de 7
días.

## Versiones soportadas

Solo la última versión recibe correcciones. `./up.sh --update` la instala.

## Qué nos interesa especialmente

- Cualquier forma de que el servidor, un respaldo o un tercero lea datos del
  vault en claro, la contraseña maestra o la Vault Key.
- Fallas en la criptografía: reutilización de nonces, AAD que no amarra el
  elemento, derivación de llaves débil o mal usada.
- Acceso a un vault sin la contraseña maestra ni un dispositivo autorizado:
  tokens, revocación de dispositivos, límite de intentos, WebAuthn/PRF.
- Secretos que terminen en texto plano (logs, caché, IndexedDB, portapapeles
  que no se limpia, mensajes de error).
- Peticiones del navegador a sitios de terceros que revelen qué cuentas hay en
  el vault.
- Inyección (SQL, XSS, SSRF en la descarga de íconos) o ejecución de comandos en
  la API o en `up.sh`.

## Al autohospedar

- Nunca subas `.env`, respaldos (`backups/`), volcados de base de datos ni
  archivos `.keyme`: `.gitignore` ya los excluye.
- No expongas el puerto de Keyme a internet. Usa Tailscale Serve, nunca Funnel.
