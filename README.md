<img src="web/public/perch.svg" alt="perch" width="360">

# perch: portable durable objects applications 

A perch application holds Durable Objects data and code in a single file. If a spreadsheet with macros and data is an `xlsx` file then a `perch` file contains Durable Objects code and data.

The goals of perch is to enable:

- people to build CRUD style applications with minimal external dependencies
- collaboration with agents through a built-in MCP development environment
- consistent runtime experience between local and cloud
- enable easy sharing and collaboration through a single file object

## Prototype Constraint Loosening

Building `perch` will require loosening constraints:

- Workerd stores into a `--data-dir`. So, instead of trying to put everything into a single file we will use a directory for now. Perhaps the easy answer is `perch save` to generate a [SQLite Archive File]( https://www.sqlite.org/sqlar.html).

## Research Tasks

- 

## Developer Documentation

- The runtime is [workerd](https://workerd.dev). `workerd` enables portability between local and cloud.
- Application code is versioned via [Durable Git](https://github.com/philips/durable-git) running inside of perch. `git` enables external tool use and human introspection.
- Agents modify the application without a separate dev environment via MCP. `perch mcp` is a Worker and Durable Objects that modify the code directly in git and provide "preview" semantics.

## Future Work

- Authorization: embeddable Zanzibar-like https://github.com/Joshua-Fields/pemba
- Visual Management Interface: a spreadsheet like interface for managing Durable Objects data and code.
- Patch workerd to operate its `data dir` on top of a sqlite file instead of spreading out all over the filesystem.

## The MCP wrapper

`perch mcp todo.perch` serves tools for editing Durable Object code and inspecting the underlying databases.

## Sharing an app without its data

```sh
perch new shared.perch --like my.perch
```

builds a new file with the same code, static files and stored tests, and
nothing else: no tables, no rows, no key-value entries, no alarm, no earlier
check-ins. The data is never written to the copy, so there is nothing to
recover from it; deleting rows from a duplicate of the file would leave them
in its free pages. The code builds its tables, empty, the first time it runs.

If the app needs reference data to work (a default list, settings), have the
code create it, or add it to the copy afterwards.

## Licence

perch is free software: you can redistribute it and modify it under the terms
of the GNU Affero General Public License, version 3, as published by the Free
Software Foundation. It comes with no warranty. See [LICENSE](LICENSE).

The license covers perch itself: the binary, the runtime, the browser runtime
and the site. The objects you build with it, their code and their data, are
yours. If you run a modified perch as a network service, the AGPL asks you to
offer that modified source to its users.

Copyright (C) 2026 [Infinite Logic PBC](https://infinitelogic.org).
