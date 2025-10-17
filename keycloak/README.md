# Keycloak Broker Assets

This directory holds the declarative configuration used to bootstrap the Keycloak instance that brokers Okta logins for the Doubtfire stack.

- `realm/doubtfire-realm.json` pre-creates the `doubtfire` realm, the Okta SAML identity provider, realm roles, and the `doubtfire-web` and `doubtfire-api` clients with the flows required by the SPA and API.
- `realm/okta-idp-metadata.xml` is a placeholder. Replace its contents with the SAML metadata XML exported from the Okta application that represents the identity provider.

The development docker-compose files mount the `realm` directory into `/opt/keycloak/data/import`. When the Keycloak container boots with `start-dev --import-realm` it automatically imports the realm definition and metadata.
