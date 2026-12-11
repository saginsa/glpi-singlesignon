# Single Sign-On for GLPI

> **This is a GLPI 10 maintenance fork** (branch [`glpi10`](https://github.com/saginsa/glpi-singlesignon/tree/glpi10), releases `1.4.x`).
> The upstream project [edgardmessias/glpi-singlesignon](https://github.com/edgardmessias/glpi-singlesignon) supports GLPI 11+ only (1.5+/2.x);
> its last release for GLPI 10, 1.4.0, does not let LDAP users log in. If you run GLPI 11 or newer, use upstream.
>
> **1.4.1 fixes** (see [CHANGELOG](CHANGELOG.md)): login of users imported from LDAP, session lost right after login,
> redirect to a stale page after login, local duplicates of LDAP users; adds a Russian translation.
>
> **Login page modes.** With *IsDefault* = No the login page shows a "Login with &lt;provider&gt;" button under the
> regular form. With *IsDefault* = Yes the login page redirects straight to the provider; the regular GLPI form stays
> available at `https://<glpi>/index.php?noAUTO=1` (also use it in scripts that log in through the web form).
>
> **Keycloak / OpenID Connect** (provider type *Generic*): Authorize URL `https://<kc>/realms/<realm>/protocol/openid-connect/auth`,
> Access Token URL `…/token`, Resource Owner Details URL `…/userinfo`, scope `openid profile email`.
> The plugin takes the login from the `username` claim (not `preferred_username`): add a *User Property* mapper
> `username` → claim `username` (userinfo) to the client, or enable *Use Email as Login*.
>
> **Upgrade from 1.4.0:** replace the files in `plugins/singlesignon`, then in *Setup > Plugins* update and enable the
> plugin (or `bin/console plugin:install singlesignon && bin/console plugin:activate singlesignon`). Providers are kept.


![Lint](https://github.com/edgardmessias/glpi-singlesignon/workflows/Lint/badge.svg)
[![CodeFactor](https://www.codefactor.io/repository/github/edgardmessias/glpi-singlesignon/badge)](https://www.codefactor.io/repository/github/edgardmessias/glpi-singlesignon)
[![Total Downloads](https://img.shields.io/github/downloads/edgardmessias/glpi-singlesignon/total.svg)](https://github.com/edgardmessias/glpi-singlesignon/releases)
[![Current Release](https://img.shields.io/github/release/edgardmessias/glpi-singlesignon.svg)](https://github.com/edgardmessias/glpi-singlesignon/releases/latest)

Single sign-on (SSO) is a property of access control of multiple related, yet independent, software systems. With this property, a user logs in with a single ID and password to gain access to any of several related systems.

# Installation
 * Uncompress the archive to the `<GLPI_ROOT>/plugins/singlesignon` directory
 * Navigate to the Configuration > Plugins page,
 * Install and activate the plugin.

# Usage
 * Go to `Configuration > Single Sign-On` and add a provider
 * To test, do logout and try login with links below login page `Login with <name>`

# Available providers
 * Azure - https://docs.microsoft.com/azure/app-service/configure-authentication-provider-aad
 * Facebook - https://developers.facebook.com/docs/apps/
 * GitHub - https://developer.github.com/apps/building-oauth-apps/creating-an-oauth-app/
 * Google - https://developers.google.com/identity/protocols/OpenIDConnect
 * Instagram - https://www.instagram.com/developer/authentication/
 * LinkedIn - https://docs.microsoft.com/en-us/linkedin/shared/authentication/authorization-code-flow?context=linkedin/context
 * Generic - Allow to define custom URLs
 * Zitadel - use _Generic_ and see parameters in [Generic Examples - Zitadel](https://github.com/edgardmessias/glpi-singlesignon/wiki/Generic-Examples-%E2%80%90-Zitadel)

# Adding translations
If your preferred language is missing. You can add your own [translation on Transifex service](https://app.transifex.com/eduardomozart/glpi-singlesignon/languages/).

# Adding a new release
To create a new release of this plugin automatically through GitHub Actions (Workflow), edit the file ``plugin.xml`` to include the new version tag, GLPI compatible version and download URL and create a new branch. Remember to edit the ``setup.php`` file for the new plugin version.

# Screenshots

![image 1](./screenshots/image_1.png)
![image 2](./screenshots/image_2.png)

# Donation
<table border="0">
 <tr>
    <td align="center">
    PayPal <br>
       <a href="https://www.paypal.com/donate?hosted_button_id=5KHYY5ZDTNDSY">
          <img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif">
       </a>
    </td>
    <td align="center">
       Pix (Brazil) <br>
       <img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=00020126680014BR.GOV.BCB.PIX013628571c52-8b9b-416c-a18f-8e52460608810206Doa%C3%A7%C3%A3o5204000053039865802BR5923Edgard%20Lorraine%20Messias6009SAO%20PAULO61080540900062160512NU50UnEaVM0H63042A45"> <br>
       28571c52-8b9b-416c-a18f-8e5246060881
    </td>
 </tr>
</table>
