# Cómo contribuir a Keyme

¡Gracias por querer ayudar! Toda aportación cuenta: reportar errores, proponer
ideas, mejorar la documentación o enviar código.

## Antes de empezar

- Para cambios grandes (un tipo de elemento nuevo, cambios al formato cifrado o
  a la API) abre primero un issue para acordar el enfoque.
- Para integrar un PR necesitas firmar el [CLA](CLA.md). En tu primer PR el bot
  de CLA Assistant te deja un enlace: entras con tu cuenta de GitHub y aceptas.
  Se firma una sola vez.
- Sigue el [código de conducta](CODE_OF_CONDUCT.md).
- Las fallas de seguridad **no** van en issues: sigue [SECURITY.md](SECURITY.md).

## Preparar el entorno

Requisitos: Docker con Compose v2. Para trabajar sin Docker: Node 24+ y PHP 8.5
con Composer y PostgreSQL.

```sh
git clone https://github.com/<tu-usuario>/Keyme.git
cd Keyme
./up.sh            # levanta el stack con secretos aleatorios
./up.sh --test     # crypto, modelos y API
```

Solo la PWA y los paquetes, sin Docker:

```sh
npm ci
npm test -w @keyme/crypto -w @keyme/models
npm start -w @keyme/web
```

## Convenciones

- **Idioma**: documentación, mensajes al usuario y commits en español.
  Identificadores, archivos y rutas en inglés.
- **Formato**: Prettier en la PWA (`apps/web/.prettierrc`) y Pint en la API.
- **Cabecera** en cada archivo de código nuevo (`.ts`, `.mjs`, `.php`, `.sh`):

  ```ts
  // SPDX-License-Identifier: GPL-3.0-only
  // Copyright (C) 2026 Abdiel Chávez
  ```

  En PHP va justo después de `<?php`; en shell, con `#`, después del shebang.
- **Zero-knowledge**: el servidor nunca recibe datos en claro. Toda la
  criptografía vive en `packages/crypto` y usa libsodium; nada de primitivas
  propias. Ver [docs/security.md](docs/security.md) y [docs/format.md](docs/format.md).
- **Formato cifrado**: un cambio en `packages/crypto` o `packages/models` debe
  seguir leyendo los vaults existentes y conservar los vectores de prueba.
- **Pruebas**: todo cambio de comportamiento lleva prueba.
- **Commits**: [Conventional Commits](https://www.conventionalcommits.org/es/) en
  español y con el asunto en minúsculas: `feat: …`, `fix(api): …`, `docs: …`.
- **Changelog**: si el usuario nota el cambio, agrega una entrada en
  `CHANGELOG.md` bajo `## [Unreleased]`. La versión la sube el mantenedor con
  `./up-version.sh`.

## Flujo de un PR

1. Haz fork y crea una rama desde `main` (`feature/<nombre>`).
2. Haz tus cambios con pruebas.
3. `./up.sh --test`.
4. Abre el PR llenando la plantilla.
5. CI y el CLA deben quedar en verde.

## Licencia de tus aportes

El proyecto se distribuye bajo GPL-3.0-only. Al firmar el CLA conservas el
copyright de tu aporte y otorgas al titular del proyecto una licencia que le
permite distribuirlo también bajo otras licencias.
