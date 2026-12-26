# windows-app-template

Level: Installed by others

Read [AGENTS.workflow.md](AGENTS.workflow.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/csharp.md`, `code/shell.md`, `code/typescript.md`.

## Commands

```bash
dotnet restore Kof22App.slnx -p:Platform=x64 --locked-mode && dotnet build Kof22App.slnx -p:Platform=x64 -warnaserror && dotnet test Kof22App.slnx -p:Platform=x64 --no-build --filter "FullyQualifiedName!~UiTests"
```

## Map

`.template.config/` defines substitutions. `TEMPLATE.md` explains setup and `src/` and `tests/` form the seed solution.

## Traps

Check generated names in a disposable project. Keep signing identities and real release endpoints out of the template.

## Differences

None.
