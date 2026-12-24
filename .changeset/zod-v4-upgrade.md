---
'@aws-amplify/backend-output-schemas': major
'@aws-amplify/platform-core': major
'@aws-amplify/cli-core': major
'@aws-amplify/backend-cli': major
'@aws-amplify/client-config': major
'@aws-amplify/deployed-backend-client': major
---

Upgrade zod from v3 to v4.

BREAKING CHANGE: these packages now depend on zod v4 and expose zod v4 types in their public API
(for example the schemas in `@aws-amplify/backend-output-schemas` and `ZodSchemaTypedConfigurationFile` in `@aws-amplify/platform-core`).
Consumers that import these schemas or types must upgrade their own `zod` dependency to `^4.4.3`.
