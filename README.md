# MCmod_SillyPlugin_quadaFork

A fork of the Figura add-on [SillyPlugin](https://github.com/Figura-Solstice/SillyPlugin) for Minecraft 1.21.8 (Fabric).
It builds against the Figura fork [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork) and adds new `silly` Lua functions, `/figura` subcommands and a key binding.
It is an unofficial fork and is not affiliated with the original authors.
Made with AI tools.

## At a glance

| | |
|---|---|
| Version | `1.2.0-alpha.7` |
| Minecraft | 1.21.8, Fabric |
| Requires | MCmod_Figura_quadaFork `0.1.6.4+1.21.8` (not on the official Maven) |
| Java | 21 |
| Build setup | Stonecutter and modstitch, as in upstream |

Upstream may publish a jar with the same version name.
Get this fork's jar from the [Releases](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/releases) page of this repository.
Before you report a problem upstream, make sure this fork does not cause it.

## What it does

- `silly:getCameraType()` and `silly:isFirstPerson()` tell any avatar script whether the viewer is in first person.
- `silly:getThirdPersonRot(part)` and `silly:getThirdPersonPos(part)` give the third-person pose of a vanilla part, even in first person.
- `silly:getSkinModel(...)` returns `"SLIM"` or `"WIDE"`, also for players who are not online.
- `silly:getSkin` keeps a separate texture per player and never stops the avatar when a lookup fails.
- `silly:setBoundingBoxScale(...)` scales the shown hitbox of the player or mob wearing the avatar.
- `silly:setSprintParticles(enabled)` turns the sprint particles on or off.
- `silly:setSwimAllowed(allowed)` blocks or allows swimming for the host.
- `silly:setHandBobScale` and `silly:setHandSwayScale` scale the first-person hand bob and sway.
- `/figura upload <main|server|both>` and `/figura reload self|nonhost|all` add upload targets and reload scopes.
- A key binding reloads all avatars.
- Cheat-like features follow the client setting `CHEATS` instead of server opt-ins.

![setBoundingBoxScale example](docs/images/bounding_box_scale.webp)

## More

The [wiki](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/wiki) has the details.

- [Lua API](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/wiki/Lua-API): every new `silly` function
- [Commands and keys](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/wiki/Commands-and-keys)
- [Cheats setting](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/wiki/Cheats-setting)
- [Changes from upstream](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/wiki/Changes-from-upstream): the 1.21.8 port and the code paths
- [Building](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/wiki/Building)
- [History](https://github.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/wiki/History): version numbers and releases

## License

MIT, the same as upstream (`LICENSE.txt`).
Parts that come from the template are under `TEMPLATE_LICENSE` (CC0).
The upstream README is kept as `README.upstream.md`.
