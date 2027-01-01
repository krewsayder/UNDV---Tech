# Managing Apps

This applies to any type of app, such as a website, Discord bot or desktop app.

## Start a new app

1. Check the [app list](../apps/README.md) and [all requests](https://github.com/krewsayder/UNDV---Tech/issues?q=is%3Aissue), including closed ones, for something similar. If you find an app, talk to its owner.
2. [Open a request](https://github.com/krewsayder/UNDV---Tech/issues/new/choose), or raise it in Discord and have someone log it.
3. Get approval from a [Discord Admin](personas.md#discord-admin), and note it on the request.
4. Add it to this repository as described below, with the status **Planned**, and build it your way.
5. When it is ready, complete its page, add any guides to the [guide list](../guides/README.md), and change its status to **Available**.

## Add an app to this repository

Every app needs the following before its pull request can be approved. Apps already in use do not need a request or approval first.

1. **A page:** copy [the template](../apps/_template/README.md) to `apps/<app-name>/README.md` and fill it in. Other files in the template are optional.
2. **An app list entry:** add it to the [app list](../apps/README.md), with the name linked to its page.
3. **An owner:** add them to [Personas](personas.md#developer).
4. **Any external services:** add the app under each one it uses in [External Services](../system/external-services.md).
5. **Any guides:** link them from the [guide list](../guides/README.md).

The `add-app` skill can do this with you.

## Change an existing app

Changes are up to its owner. Ask a Discord Admin if it needs new Discord permissions.

## Retire an app

1. Let its users, a Discord Admin and the owners of any connected apps know. Note it on the app's roadmap, if it has one.
2. Turn it off, and have a Discord Admin remove any Discord permissions.
3. Change its status to **Retired**, and add a note to its page with any replacement.
4. Remove it from the [guide list](../guides/README.md) and [External Services](../system/external-services.md). Keep its folder for reference.
