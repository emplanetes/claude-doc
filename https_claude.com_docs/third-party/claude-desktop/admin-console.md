---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://claude.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Deploy with Enterprise Admin Console

> Manage your organization's Claude Desktop 3P configuration centrally with the Enterprise Admin Console, hosted by Anthropic

With the Enterprise Admin Console, Anthropic hosts your organization's [Claude Desktop 3P](https://claude.com/docs/third-party/claude-desktop/overview.md) configuration. You manage it in a browser instead of deploying an [MDM](https://claude.com/docs/third-party/claude-desktop/mdm.md) profile or running a [bootstrap server](https://claude.com/docs/third-party/claude-desktop/bootstrap.md).

Users sign in to Claude Desktop with their work account. The app downloads the settings that apply to them and sends every model request to your inference provider.

![Diagram of Claude Desktop on a user's device, with two connections. The user signs in to your organization, and the app downloads its settings from the admin console, which Anthropic hosts. The app sends prompts and files to your inference provider, which returns responses.](https://mintcdn.com/claude-ai/4Bk9bSSQ6ntY5hfz/images/third-party/admin-console-flow.svg?fit=max\&auto=format\&n=4Bk9bSSQ6ntY5hfz\&q=85\&s=d0678638c51582c15b4cf55c1c753e7e)

Prompts, responses, and files go to your provider. Anthropic holds your user list and the settings you save. For more of what Anthropic stores, see [Where your data goes](https://claude.com/docs/third-party/claude-desktop/admin-console-data.md). For your firewall, see [Required hosts](#required-hosts).

## Set up the admin console

If your devices already have a Claude Desktop configuration, [prepare to migrate them](https://claude.com/docs/third-party/claude-desktop/admin-console-migration.md#migrate-an-existing-fleet-to-the-admin-console) before anyone signs in.

**1. Request an organization**

Ask your Anthropic representative for the Enterprise Admin Console, and name a Primary Owner. Anthropic creates a Claude Enterprise organization for your deployment and emails that person an invitation. To continue, you need the Owner or Primary Owner role in the new organization.

If your company already has a Claude organization, or you also want a test organization, first see [Share single sign-on between organizations](#share-single-sign-on-between-organizations).

**2. Connect your identity provider**

[Set up single sign-on](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso) before you invite users. Single sign-on is recommended but optional. Without it, invited users sign in with their work email address.

Then add users:

* **For a pilot**: keep the default **Invite only** setting, so only people you invite can join
* **For a wider rollout**: let people join at their first sign-in, or sync them from your directory, with [JIT or SCIM provisioning](https://support.claude.com/en/articles/13133195-set-up-jit-or-scim-provisioning)

**3. Configure Claude Desktop**

Sign in at [claude.ai](https://claude.ai), switch to the new organization, and go to **Organization settings > Desktop 3P > Connection**. Choose your inference provider and [how users authenticate to it](#choose-how-users-authenticate-to-your-provider), then click **Save changes**. You can [import an existing configuration file](https://claude.com/docs/third-party/claude-desktop/admin-console-migration.md#start-from-an-existing-configuration-file) instead.

Then review the [other settings pages](#what-you-can-configure), which you can save only after you save a connection.

**4. Prepare devices**

Before the first user signs in, ensure that:

* Devices run the [latest Claude Desktop release](https://claude.com/docs/third-party/claude-desktop/installation.md) on macOS, Windows, or Linux ([beta](https://code.claude.com/docs/en/desktop-linux))
* Devices can reach the [required hosts](#required-hosts)
* Any Claude Desktop MDM profile sets only [app-behavior keys](https://claude.com/docs/third-party/claude-desktop/mdm.md#update-keys-and-managed-precedence) and `forceLoginOrgUUID`. Otherwise, see [Devices with a managed profile](https://claude.com/docs/third-party/claude-desktop/admin-console-migration.md#devices-with-a-managed-profile).
* You have added the [device, network, and provider controls](https://claude.com/docs/third-party/claude-desktop/admin-console-sign-in.md#limit-claude-desktop-to-your-organization) that you want. The console alone doesn't keep a device on your settings.
* Each user has their own computer login, because members who [share a login](https://claude.com/docs/third-party/claude-desktop/admin-console-data.md#shared-computers) see each other's conversations

**5. Onboard users**

Try these steps on a test device, then send them to your users:

1. Open Claude Desktop and sign in with your work email address.
2. When the app shows "Your organization's Claude settings have changed. Restart to apply them.", click **Restart**. If you [belong to another Claude organization](https://claude.com/docs/third-party/claude-desktop/admin-console-sign-in.md#users-in-more-than-one-claude-organization) and see **Switch and restart**, click that instead.
3. If the app asks, sign in to your inference provider or gateway.

**6. Check the result**

The account menu at the bottom of the sidebar shows your organization's name, and **Settings > Privacy** names your inference provider. If not, see [Troubleshoot setup](#troubleshoot-setup).

### Required hosts

In addition to the hosts listed on [Telemetry and egress](https://claude.com/docs/third-party/claude-desktop/telemetry.md), devices need to reach these hosts:

* **At every launch and while the app runs**: `api.anthropic.com`. [Usage analytics](https://claude.com/docs/third-party/claude-desktop/admin-console-analytics.md#usage-analytics) reports go to this host too.
* **When a user signs in**: `claude.ai`, `assets-proxy.anthropic.com`, `hcaptcha.com`, `*.hcaptcha.com`, and `challenges.cloudflare.com`
* **When a user signs in with single sign-on**: also `api.workos.com` and `sso.claude.com`

### Share single sign-on between organizations

If no existing organization has verified the Primary Owner's email domain, the new organization starts with its own sign-in settings. Organizations with separate sign-in settings can't verify the same domain. To share single sign-on and verified domains, name the same Primary Owner:

* **An existing Claude organization has verified your domain**: name its Primary Owner for the new organization. The new organization uses the same single sign-on connection, SCIM directory, and verified domains. Your existing organization doesn't change.
* **You want several new organizations**: [verify the Primary Owner's email domain](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso) in the first organization before you ask for the next

You still choose, for each organization, how people join it and which identity provider groups it uses.

### Troubleshoot setup

To see where the app read its configuration from, go to **Help > Troubleshooting > Generate Diagnostic Report** in Claude Desktop. Then find what the user sees:

* **Standard Claude Desktop after clicking Restart**: check that you saved the **Connection** page. Then ask the user to quit and reopen the app, and restart when prompted.
* **A message at sign-in that the browser couldn't be verified**: allow `hcaptcha.com` and `*.hcaptcha.com`
* **Can’t reach api.anthropic.com**: restore access to that host. The app retries in the background, or immediately if the user quits and reopens it.
* **Couldn’t load your organization’s configuration**: check for a proxy or web filter that answers in place of `api.anthropic.com`, for example with a 403 block page

## Choose how users authenticate to your provider

Users authenticate to your provider separately from their Claude sign-in. Choose how in the **Credential kind** field on the **Connection** page. Use an interactive sign-in wherever your provider offers one, so that you have no shared credential to distribute or rotate.

| Provider | Recommended credential kind | Fields to fill in |
| - | - | - |
| [LLM gateway](https://claude.com/docs/third-party/claude-desktop/gateway.md#single-sign-on-with-your-identity-provider), with your identity provider | **Interactive sign-in** | **Gateway SSO IdP (OIDC)**, with your issuer URL and client ID |
| [Gateway that runs its own sign-in](https://claude.com/docs/third-party/claude-desktop/gateway.md#single-sign-on-configuration-keys), such as a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway) | **Interactive sign-in** | Leave **Gateway SSO IdP (OIDC)** empty |
| [Amazon Bedrock](https://claude.com/docs/third-party/claude-desktop/bedrock.md#in-app-aws-sign-in), with IAM Identity Center | **Interactive sign-in** | **AWS SSO start URL**, **AWS SSO region**, **AWS SSO account ID**, and **AWS SSO role name** |
| [Google Cloud's Agent Platform](https://claude.com/docs/third-party/claude-desktop/vertex.md#in-app-google-sign-in), with Google accounts | **Interactive sign-in** | **Vertex OAuth client ID** and **Vertex OAuth client secret**, from your own Desktop-app OAuth client |
| [Google Cloud's Agent Platform](https://claude.com/docs/third-party/claude-desktop/vertex.md#in-app-workforce-identity-sign-in), with another identity provider | **Workforce Identity** | **Workforce Identity audience** and **Workforce Identity IdP (OIDC)** |
| [Microsoft Foundry](https://claude.com/docs/third-party/claude-desktop/foundry.md#in-app-entra-id-sign-in) | **Interactive sign-in** | **Entra ID tenant ID**, **Entra ID client ID**, and optionally **Entra ID sign-in flow** |
| [Bedrock Mantle](https://claude.com/docs/third-party/claude-desktop/mantle.md) | **Helper script** | **Helper script**, with the path of a script that prints the bearer token |

Tokens from these sign-ins are stored only on the user's device. With an LLM gateway and your identity provider, the app sends the user's token to your gateway on every request, and your gateway validates it.

Depending on the provider, you can also choose these credential kinds:

* **Identity provider sign-in (OIDC)**: for example, for [Amazon Bedrock behind an authenticating proxy](https://claude.com/docs/third-party/claude-desktop/bedrock.md#sign-in-with-your-identity-provider)
* **Cloud vendor profile**: an AWS profile or Google Cloud credentials file that you deploy to each device
* **Helper script**: a [credential helper](https://claude.com/docs/third-party/claude-desktop/credential-helper.md), for a credential that comes from a tool on the device. The console stores the script's path, not the script. The script runs under the user's operating-system account. Install the script at the same absolute path on every device, in a location that users can't modify. For a fleet of macOS and Windows devices, put the Windows path in **Helper script (Windows)**.

## What you can configure

The console sets the same [configuration keys](https://claude.com/docs/third-party/claude-desktop/configuration.md) as MDM and bootstrap delivery, apart from its [limitations](#limitations). Find them under **Organization settings > Desktop 3P**:

| Page | Main settings |
| - | - |
| **Connection** | Inference provider, authentication, request headers, models, cost-estimate rates, and [**Desktop sign-in**](https://claude.com/docs/third-party/claude-desktop/admin-console-sign-in.md) |
| **Capabilities** | [Unified Claude](#unified-claude-in-the-admin-console) and Code, allowed folders and hosts, permission modes, tool policy, the [built-in browser](https://claude.com/docs/third-party/claude-desktop/browser.md#manage-the-built-in-browser-from-the-enterprise-admin-console), users' own skills and plugins, [skill scanning](https://claude.com/docs/third-party/claude-desktop/extensions.md#skill-scanning), [Design and Slides](https://claude.com/docs/third-party/claude-desktop/design-and-slides.md), organization instructions, and [**Claude.ai data import**](https://claude.com/docs/third-party/claude-desktop/import.md) |
| **Connectors** | Managed MCP servers, [built-in connectors](https://claude.com/docs/third-party/claude-desktop/built-in-connectors.md), users' own MCP servers, and desktop extensions |
| **Telemetry & updates** | [Telemetry to Anthropic](https://claude.com/docs/third-party/claude-desktop/admin-console-data.md#telemetry-defaults) (on by default), [usage analytics](https://claude.com/docs/third-party/claude-desktop/admin-console-analytics.md#usage-analytics), OpenTelemetry export, update policy, the [relaunch window and re-check interval](#configuration-updates), and [audit log export](https://claude.com/docs/third-party/claude-desktop/admin-console-analytics.md#export-audit-logs) |
| **Limits** | A per-user token limit and its window, and [automatic deletion of idle sessions](https://claude.com/docs/third-party/claude-desktop/data-storage.md#automatic-deletion-of-idle-sessions) |
| **Appearance** | Banner, end-user attribution, feature announcements, and deprecation warnings |
| **Plugins** | [Plugin marketplaces](https://claude.com/docs/third-party/claude-desktop/extensions.md#plugin-marketplaces-admin). The app doesn't add Anthropic's or [Salesforce's](https://claude.com/docs/third-party/claude-desktop/connectors-salesforce.md) on its own, so choose them from the **Add** menu, under **Curated by Anthropic** or **From partners**. |

A setting takes effect only on Claude Desktop releases that support it, so a device on an earlier release gets a new restriction only after it updates. The [configuration changelog](https://claude.com/docs/third-party/claude-desktop/configuration-changelog.md) lists the release that added each key.

### Keep secrets out of the console

Don't enter API keys, bearer tokens, or passwords in the console. The console has no field for them. It refuses to save any API key, token, or secret that it recognizes anywhere in the configuration, except the [client secret of a Google Desktop-app OAuth client](https://claude.com/docs/third-party/claude-desktop/admin-console-data.md#content-and-credentials) in the settings for Google sign-in to your provider or to a managed MCP server.

Use request headers only for routing and tenant values, because the console stores each header value and delivers it to users' apps.

To supply a secret, install a helper script at the same absolute path on every device, in a location that users can't modify. Enter the path in the matching field:

* **A credential or header for model requests**: the [**Helper script**](https://claude.com/docs/third-party/claude-desktop/credential-helper.md#what-the-helper-must-do) field, with that credential kind
* **A header for your OpenTelemetry collector**: the [**OTLP headers helper script**](https://claude.com/docs/third-party/claude-desktop/telemetry.md#collector-endpoint-and-headers) field
* **A header for a managed MCP server**: the **Headers helper script** field
* **An MCP server's confidential OAuth client secret**: the **Client secret helper script** field
* **Environment variables for a local MCP server**: the **Environment helper script** field

The [`managedMcpServers` schema](https://claude.com/docs/third-party/claude-desktop/configuration#managedmcpservers) describes the output of each MCP script. For an MCP server that supports OAuth, set **OAuth** on the **Connectors** page to **Auto-register (dynamic client registration)** or **Bring your own client**, and each user signs in through the browser. [Set up sign-in for managed MCP servers](https://claude.com/docs/third-party/claude-desktop/mcp-sign-in.md) explains whether the server also needs a client secret.

### Per-group permission policies

To give one group different settings, go to **Organization settings > People > Permission policies** after you save the **Connection** page. Click **Add permission policy**, pick a group, and set only the settings that should differ. Each group can have one policy, including groups synced from your identity provider.

A policy can change most settings, with these limits:

* **Connection**: the provider, its endpoint, and how users authenticate are organization-wide
* **Models and managed MCP servers**: a policy can narrow the organization-wide lists but can't add to them
* **Plugin marketplaces**: a policy's list replaces the organization-wide list

Policies are ranked in the order shown on the page, and you drag them to change the ranking. When a user has several policies, these rules apply:

* **Most settings, including the model list**: each comes from the highest-ranked policy that sets it, or else from the organization-wide settings
* **Managed MCP servers**: the user gets every server that any of their policies selects
* **OpenTelemetry settings, token limit, banner, Auto mode rules, and Claude.ai data import settings**: for each of these, only the highest-ranked policy that sets any part of it applies. The parts that this policy leaves unset keep the organization-wide value.

For example, the first policy turns Code off and selects the wiki server, and the second sets a token limit and selects the tickets server. A user in both groups has Code off, the token limit, and both servers.

### Unified Claude in the admin console

[Unified Claude](https://claude.com/docs/third-party/claude-desktop/unified-claude.md) combines chats and longer tasks into one experience. It is [on by default](https://claude.com/docs/third-party/claude-desktop/unified-claude.md#enabling-unified-claude) in current versions of Claude Desktop.

To turn it on or off, go to **Organization settings > Desktop 3P > Capabilities**, use the **Unified Claude** switch under **Allowed surfaces**, and click **Save changes**. The switch sets [`desktopHome`](https://claude.com/docs/third-party/claude-desktop/configuration#desktophome) to `standard` or `off`. Turning it off turns off the Claude tab and doesn't affect Code. A group's policy has its own switch.

> [!WARNING]
>
> The **Unified Claude** switch replaces the earlier switches **Chat** and [**Advanced file analysis**](https://claude.com/docs/third-party/claude-desktop/chat.md#advanced-file-analysis), and the switch that set `coworkTabEnabled`, which the console no longer shows. If you haven't saved the **Unified Claude** switch, your earlier settings decide what members get in current versions of Claude Desktop:
>
> * **Chat or tasks were on**: members get Unified Claude, with tasks, even if you turned off the switch that set `coworkTabEnabled`.
> * **Only Code was on, with chats and tasks turned off**: members keep only Code. The console keeps Unified Claude off for them, with no end date. You don't need to do anything.

### Localhost base URLs

The **Gateway base URL**, **Bedrock base URL**, and **Vertex AI base URL** fields on the **Connection** page take an `https://` URL. They also accept `localhost`, `127.0.0.1`, or `[::1]` over `https://` or `http://`, which requires Claude Desktop 1.52386.0 or later on every device.

Use a localhost address only when you run a proxy or tunnel to your provider on every device, because Claude Desktop sends model requests to whatever program answers at that address.

## Manage your deployment

Follow the guide for your task:

* [Limit Claude Desktop to your organization](https://claude.com/docs/third-party/claude-desktop/admin-console-sign-in.md#limit-claude-desktop-to-your-organization), or [keep a device on its managed profile](https://claude.com/docs/third-party/claude-desktop/admin-console-sign-in.md#keep-a-device-on-its-managed-profile)
* Manage [blocked accounts](https://claude.com/docs/third-party/claude-desktop/admin-console-sign-in.md#block-other-accounts-in-claude-desktop) and [users in more than one organization](https://claude.com/docs/third-party/claude-desktop/admin-console-sign-in.md#users-in-more-than-one-claude-organization)
* [Migrate an existing fleet](https://claude.com/docs/third-party/claude-desktop/admin-console-migration.md#migrate-an-existing-fleet-to-the-admin-console), or [import a configuration file](https://claude.com/docs/third-party/claude-desktop/admin-console-migration.md#start-from-an-existing-configuration-file)
* Use the console on [devices with a managed profile](https://claude.com/docs/third-party/claude-desktop/admin-console-migration.md#devices-with-a-managed-profile)
* View [usage analytics](https://claude.com/docs/third-party/claude-desktop/admin-console-analytics.md#usage-analytics) and [audit administrator changes](https://claude.com/docs/third-party/claude-desktop/admin-console-analytics.md#audit-administrator-changes)
* Review the [telemetry defaults](https://claude.com/docs/third-party/claude-desktop/admin-console-data.md#telemetry-defaults) and the [configuration kept on devices](https://claude.com/docs/third-party/claude-desktop/admin-console-data.md#configuration-kept-on-devices)
* [Manage the configuration with the Admin API](https://claude.com/docs/third-party/claude-desktop/admin-console-api.md)
* Apply some of the same settings to [Claude Code in the terminal](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code.md) and [Claude for Microsoft 365](https://claude.com/docs/office-agents/admin-console.md)

### Configuration updates

The app picks up changes at launch. A running app also checks about every 10 minutes by default, and after the device wakes:

* **Some settings, such as the token limit and the banner**: these apply without a relaunch
* **Other settings**: the user has 24 hours to relaunch. The app then requires a restart, and restarts itself after 2 minutes of inactivity. Connection and credential settings never change in a running session.

To change the 24 hours, set **Configuration relaunch window** on the **Telemetry & updates** page to a value from 0 to 336 hours. With 0, the app requires the restart as soon as it sees the change.

If a change to a setting affects where users' apps connect or sign in, or what can run on their devices (including when permission policies are added, removed, or reordered), Owners receive an email alert with the identity of the administrator who made the change.

### When the Claude sign-in expires

About once a month, a user's Claude sign-in expires, and the app asks them to sign in again at its next launch.

A running app keeps its current settings, and conversations continue. Until the user signs in again, the app doesn't download configuration changes or report usage analytics. Claude Desktop 2.42304.0 or later shows **Your sign-in has expired** or **Your session has expired**, with a **Sign in again** button.

### Remove users

A user leaves your configuration by choosing **Log out** from the account menu. To move every device off the console, see [Return a fleet to MDM](https://claude.com/docs/third-party/claude-desktop/admin-console-migration.md#return-a-fleet-to-mdm).

When you remove a user from the organization, Anthropic revokes their Claude Desktop sign-in to that organization. A running app isn't interrupted. At its next launch, the app can't download your configuration. The user returns to standard Claude Desktop with **Return to Claude.ai sign-in**, or with **Restart** on a **Restart required** prompt.

> [!NOTE]
>
> Removing a user doesn't end their access to your inference provider. To stop model requests from an app that is still running, also end their access at your provider or identity provider.

A removed user's device that blocks other accounts keeps the block until it [ends or someone removes it](https://claude.com/docs/third-party/claude-desktop/admin-console-sign-in.md#unblock-other-accounts-in-claude-desktop).

## Limitations

* The [Claude API](https://claude.com/docs/third-party/claude-desktop/claude-api.md) is not available as the inference provider with the admin console.
* If a device can't reach `api.anthropic.com` at launch, the app can't connect to your inference provider until it downloads the configuration. An app that is already running keeps working if the connection to Anthropic drops.
* Bootstrap keys and settings that only make sense on the device, such as disabling claude.ai sign-in, are not available in the console.
* The console can't hold [`modelCatalogEnabled`](https://claude.com/docs/third-party/claude-desktop/configuration#modelcatalogenabled), [`modelCatalogUrl`](https://claude.com/docs/third-party/claude-desktop/configuration#modelcatalogurl), [`deploymentDisplaySubtitle`](https://claude.com/docs/third-party/claude-desktop/configuration#deploymentdisplaysubtitle), or [`deploymentLogo`](https://claude.com/docs/third-party/claude-desktop/configuration#deploymentlogo). An app managed from the console never fetches the model catalog, so it doesn't need the two catalog keys.
