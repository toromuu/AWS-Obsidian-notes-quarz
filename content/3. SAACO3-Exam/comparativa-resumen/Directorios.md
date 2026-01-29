| Característica                           | **IAM Identity Center (ex AWS SSO)**              | **AWS Directory Service – Microsoft AD (Managed)**  | **AWS Directory Service – AD Connector**      | **AWS Directory Service – Simple AD** | **Amazon Cognito**                            |
| ---------------------------------------- | ------------------------------------------------- | --------------------------------------------------- | --------------------------------------------- | ------------------------------------- | --------------------------------------------- |
| **Tipo de servicio**                     | Gestión de identidades y acceso (SSO)             | Directorio AD totalmente gestionado por AWS         | Proxy para AD local (on-premises)             | Directorio AD ligero gestionado       | Servicio de autenticación para apps web/móvil |
| **Integración con AD on-premises**       | ✅ Sí (a través de AD Connector o AWS Managed AD)  | ✅ Nativo                                            | ✅ Necesita conectividad VPN o DX              | ❌ No                                  | ❌ No directo, aunque se puede usar Lambda     |
| **Gestión de usuarios**                  | ✅ Centralizada en AWS o federada (SAML/OIDC)      | ✅ Usuarios y grupos nativos de AD                   | ❌ Gestionas usuarios desde tu AD              | ✅ Usuarios simples (limitado)         | ✅ Usuarios internos o federados               |
| **SSO a aplicaciones**                   | ✅ Integrado con AWS y apps externas (SAML)        | ⚠️ Solo vía AD Federation                           | ⚠️ Solo vía AD Federation                     | ❌ No                                  | ✅ Para apps propias con OAuth2/OpenID         |
| **Compatibilidad con AWS Console y CLI** | ✅ Acceso centralizado por permisos por cuenta/rol | ⚠️ Necesita configuración avanzada (IAM roles)      | ⚠️ Igual que Managed AD                       | ❌ No                                  | ❌ No acceso a AWS Console                     |
| **Federación (SAML, OIDC)**              | ✅ SAML / OIDC                                     | ✅ A través de AD Federation                         | ✅ A través de tu propio AD                    | ❌ No                                  | ✅ SAML, OIDC, OAuth2                          |
| **Casos de uso ideales**                 | Acceso unificado a múltiples cuentas y apps       | Integración con apps empresariales que requieren AD | Reutilizar tu AD existente sin sincronización | Pruebas, entornos no críticos         | Apps móviles, web, juegos, APIs               |
| **Alta disponibilidad**                  | ✅ Multi-AZ                                        | ✅ Multi-AZ                                          | ⚠️ Depende de AD on-premises y conectividad   | ⚠️ No recomendada para producción     | ✅ Multi-AZ                                    |
| **Precio**                               | Gratis (pago por recursos subyacentes)            | Costo mensual por tamaño y tipo de directorio       | Más barato (sin almacenamiento de usuarios)   | Más barato, pero limitado             | Paga por usuarios activos y recursos usados   |


| Necesidad clave                                       | Servicio ideal               |
| ----------------------------------------------------- | ---------------------------- |
| Acceso centralizado a múltiples cuentas de AWS y apps | **IAM Identity Center**      |
| Infraestructura Windows/AD en la nube                 | **AWS Managed Microsoft AD** |
| Reutilizar AD on-premises sin migrar usuarios         | **AD Connector**             |
| Directorio económico para pruebas o apps simples      | **Simple AD**                |
| Gestión de usuarios finales en apps web/móviles       | **Amazon Cognito**           |