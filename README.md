# ThingMaker teams

The default team catalog of [ThingMaker](https://github.com/Monteseu/ThingMaker).
ThingMaker lists it under **Teams → Browse**, where each team can be installed
in one click.

## Layout

- `thingmaker-catalog.json`: what the catalog says about itself.
- `teams/<id>.team.json`: one team per file (`thingmaker.teams`, version 3).
- `helpers/<id>.helper.json`: one helper per file, when there are any.

Files name skills and MCP servers by name only, never local ids or commands.
Local models are left for the installer to choose.

## Adding a team

In ThingMaker, open a team and choose **Export for a catalog**. Save the file
under `teams/` and open a pull request. The maintainer reviews every change.

## Your own catalog

Any git repository with this layout is a catalog: add it under
**Teams → Catalogs** as `owner/name` or a git URL. A private repository works
for anyone whose git can clone it.
