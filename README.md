<div align="center">
  <img src="assets/havencore-icon.png" alt="HavenCore icon" width="112" height="112" />
  <h1>HavenCore</h1>
  <p><strong>A calmer way to manage suppliers and fulfillment in WooCommerce.</strong></p>
  <p>Supplier workflows · order fulfillment · messaging · REST API · MCP for agents</p>
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" /></a>
    <img src="https://img.shields.io/badge/status-early%20development-orange" alt="Early development" />
  </p>
</div>

HavenCore is a WordPress plugin that brings supplier operations into one place. It helps store teams manage supplier details, coordinate order fulfillment, and communicate with suppliers. REST and MCP interfaces make supported workflows available to integrations and AI agents.

> [!NOTE]
> HavenCore is in early development. Try it on a staging site first, and back up your site before installing, upgrading, or uninstalling it.

## The short version

| Need | HavenCore helps with |
| --- | --- |
| Suppliers | Create, view, update, and safely remove supplier records |
| Fulfillment | Assign suppliers to orders and track fulfillment status |
| Communication | Keep supplier conversations and messages together |
| Automation | Use the WordPress REST API or HavenCore's MCP endpoint |
| Settings | Review supported options and their schema before changing them |

## Get started

### What you'll need

- WordPress and WooCommerce
- PHP and the extensions required by WordPress, WooCommerce, and the plugin dependencies
- A WordPress account with the capabilities required for the task

### Install from a ZIP

1. In WordPress, open **Plugins → Add New → Upload Plugin**.
2. Upload the HavenCore ZIP and install it.
3. Make sure WooCommerce is active, then activate HavenCore.
4. Open **HavenCore → Settings** and review the available options.

A distributable ZIP should contain one `haven-core/` folder with `haven-core.php` and `vendor/` inside it. The repository's `vendor/` directory includes Composer dependencies.

### Install from Git

```bash
cd wp-content/plugins
git clone https://github.com/excho0/haven-core.git haven-core
cd haven-core
composer install --no-dev --optimize-autoloader
```

Then activate HavenCore from the WordPress admin.

## Connect an MCP client

The default endpoint is:

```text
https://YOUR-SITE.example/wp-json/havencore/mcp/v1
```

Authenticate with a WordPress Application Password over HTTPS:

```http
Authorization: Basic BASE64(username:application-password)
```

Never commit or share Application Passwords, API keys, or other credentials. The namespace can be customized with the `havencore_mcp_rest_namespace` filter.

### Available workflow groups

- **Suppliers:** list, view, create, update, and delete
- **Orders:** view assignments, reassign suppliers, and manage fulfillment
- **Messaging:** list conversations, send messages, and manage read state
- **Settings:** read or update settings and retrieve the settings schema

The exact REST routes, MCP abilities, and permissions can change during development; check the implementation under `src/` and `include/` for the current contracts. Supplier deletion includes safeguards when unfulfilled orders are assigned.

## What happens when you activate it?

HavenCore creates the Supplier role when needed, sets up its database tables, and creates the plugin-managed pages. Deactivating it moves those pages to draft. **Uninstalling is destructive:** it removes HavenCore settings, role, managed pages, order metadata, and database data. Back up the site before uninstalling.

## Development

```bash
composer install
composer migrate
```

To roll back migrations in a development environment:

```bash
composer migrate:rollback
```

Keep database changes in `db/migrations`. MCP abilities are grouped by domain; keep outputs structured and compatible where possible.

## Project map

| Path | What's inside |
| --- | --- |
| `haven-core.php` | WordPress plugin entry point |
| `src/` | Bootstrap, services, views, assets, and integrations |
| `include/` | PHP classes and MCP implementation |
| `db/` | Database migrations and seeds |
| `assets/` | HavenCore brand icon |
| `vendor/` | Composer dependencies included in distributable builds |

## Troubleshooting

**MCP tools aren't showing up?** Check the endpoint, confirm the plugin is active and the WordPress user is authenticated, then reload the MCP client.

**Composer reports a missing autoloader?** Confirm `vendor/autoload.php` exists. Run `composer install`, or install a ZIP that includes `vendor/`.

**Getting an authentication or permission error?** Check the Application Password, user role, and the capabilities required for that operation.

**Need deployment or hosting guidance?** See the [Hostinger and AI Agent runbook](docs/HOSTINGER_AI_RUNBOOK.md) and the [Windows Codex setup guide](docs/SETUP_HOSTINGER_MCP_WINDOWS.md).

## Help improve HavenCore

Bug reports and pull requests are welcome. Include your WordPress and WooCommerce versions, the operation you tried, and relevant **redacted** logs. Leave out credentials, account details, and private customer data.

Before a release, the project should be checked on a clean WordPress site, including activation, database upgrades, permissions, destructive-operation safeguards, and the MCP endpoint.

## License

HavenCore's original project code is released under the [MIT License](LICENSE). Third-party libraries and bundled assets retain their own licenses; check their notices before redistribution.

Maintained by [@excho0](https://github.com/excho0).
