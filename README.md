Keycloak Image
===============

Builds the DE's Keycloak container image (`harbor.cyverse.org/de/keycloak`).
`just build` first builds the `ai-sandbox-authenticator` jar from the sibling
`../ai-sandbox-authenticator` checkout and copies its `ai-sandbox` login
theme into `themes/`, then builds the image; `just push` pushes it. See that
repo's README for what the authenticator does and its config properties.

Creating Themes
===============

Themes are used to configure the look and feel of login pages and the account management console.

Custom themes packaged in a JAR file should be deployed to the `${kc.home.dir}/providers` directory. After that, run
the `build` command to install them before starting the server.

You are also able to create your custom themes in this directory, directly. Themes within this directory do not require
the `build` command to be installed.

When running the server in development mode using `start-dev`, themes are not cached so that you can easily work on them
without a need to restart the server when making changes.

See the theme section in the [Working With Themes](https://www.keycloak.org/ui-customization/themes) documentation for
Keycloak for more details about how to create custom themes.
