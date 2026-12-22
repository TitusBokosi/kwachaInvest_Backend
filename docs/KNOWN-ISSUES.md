# Known Issues

## Backend audit findings

Last audit: 2026-12-22

| Package | Audit path | Why build-time only | Fix to wait for |
|---|---|---|---|
| `prisma` | `node_modules/prisma` and Prisma CLI dependency graph | Prisma is used for schema generation, migrations, and generated-client tooling rather than HTTP request handling. | A compatible stable Prisma 7 patch or an explicitly validated Prisma 8 migration. |
| `@prisma/config` | `node_modules/@prisma/config` | The package is loaded by Prisma configuration and CLI tooling during build or migration work. | A patched release published in the current Prisma 7-compatible line. |
| `effect` | `node_modules/@prisma/config/node_modules/effect` | Effect is used as Prisma CLI/configuration infrastructure, not as an application request-path dependency. | A patched Prisma 7 release that updates Effect past the advisory range. |
| `mysql2` | `node_modules/prisma/node_modules/mysql2` | Prisma installs mysql2 for engine/database connector support; this application uses PostgreSQL and does not import or execute mysql2. | A patched Prisma 7 release that updates mysql2 past the advisory range. |

## Audit status

- Nodemailer `11.1.0` is installed and the backend tests pass.
- Zod `4.6.7` is installed in both repositories.
- The remaining findings have no compatible in-place fix in the stable Prisma 7 dependency line.
- Do not run `npm audit fix --force` for these findings; it would introduce Prisma 8 and require migration validation.
