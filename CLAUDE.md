# Project rules for Claude

## What this is

TestCPUAndRAMUser is a dummy console application whose only purpose is to put load on a machine:
it grows a list in memory forever and reads a text file from disk in a loop, so that RAM usage,
CPU usage and file system activity can be watched in a task manager. It is deliberately an endless
loop with no exit condition and no user interface. The repository is **not** published as a NuGet
package, it ships as an Inno Setup installer that is committed into the repository.

One solution `src/TestCPUAndRAMUser.sln` with exactly one project:

- `src/TestCPUAndRAMUser/TestCPUAndRAMUser.csproj`, `OutputType` `Exe`, `ApplicationIcon`
  `CPU.ico`.

Layout inside `src/TestCPUAndRAMUser`:

- `Program.cs`: the whole application. `Main` loops forever, picks `Random.Next(0, 2)` and either
  appends a hardcoded `List<string>` to the static `TestList` (case 0, that is the RAM part) or
  calls `ReadSampleFile` (case 1, that is the file system part). `ReadSampleFile` reads `Test.txt`
  next to the executable and writes it to the console.
- `Test.txt`: 68 KB of Lorem ipsum, the payload that `ReadSampleFile` reads. Copied to the output
  directory with `CopyToOutputDirectory=Always`.
- `License.txt`: a copy of the MIT license, also copied to the output directory because the
  installer references it as its `LicenseFile`.
- `CPU.ico`: the application and installer icon.
- `GlobalUsings.cs`: exists, but is empty apart from the `IDE0065` pragma block. Everything
  `Program.cs` needs comes from `ImplicitUsings`.

`Setup/` holds the installer sources: `TestCPUAndRAMUser-Setup.iss` (Inno Setup script) and
`build-setup-files.bat` (cleans `bin` and `obj`, publishes, deletes the `*.pdb`). The built
`TestCPUAndRAMUser-Setup.exe` lands in the same folder but is **not** tracked, it is published as
an asset of the GitHub release that belongs to the tag.

Repository root: `README.md` (the only user documentation, badges and a two line description),
`Changelog.md`, `License.txt` (MIT), `.gitattributes` and `.gitignore`. `.editorconfig` lives in
`src/`, not in the root. There is no `Directory.Build.props`, no test project, no `.github` folder
and no screenshots.

## Build

```powershell
dotnet build src/TestCPUAndRAMUser.sln -c Release
```

- Single target framework `net11.0` in the one project, no multi-targeting, no
  `RuntimeIdentifiers` in the `.csproj`. The publish for the installer is pinned to `win-x64` in
  `Setup/build-setup-files.bat`, not in the project file.
- All build properties live directly in `TestCPUAndRAMUser.csproj`. There is **no**
  `Directory.Build.props` in this repository.
- `TreatWarningsAsErrors` is enabled, so every warning breaks the build, NuGet warnings (`NU****`)
  from restore included. A clean build reports zero warnings, keep it that way.
- `NU1803` (HTTP source usage during restore) is the one warning suppressed via `NoWarn`. Fix
  warnings instead of extending that list. `NuGetAudit` and `NuGetAuditMode=all` are on, so a
  vulnerable transitive package fails the build too.
- Versions come from GitVersion.MsBuild out of the git tags, for example `1.0.8-1` for the first
  commit after tag `1.0.8`. Never edit a version property or an assembly version by hand.
- Restore needs nuget.org. If a private feed is configured globally on the machine and answers 404
  for public packages, restore fails with `NU1301`. Then build with an explicit source:
  `dotnet build src/TestCPUAndRAMUser.sln --source https://api.nuget.org/v3/index.json`.
- **There are no tests.** No test project, no `dotnet test`. A behaviour change is verified by
  running the executable and watching what it does, and by checking that the publish output still
  contains `Test.txt` and `License.txt`.
- Do not run the application without a plan to stop it. It never terminates on its own, it eats
  memory until the process dies with an `OutOfMemoryException` and it writes 68 KB of text to the
  console per iteration. Start it with a timeout and kill it.

## Code conventions

Follow the surrounding code, `Program.cs` is consistent throughout:

- File header comment block with `<copyright file="..." company="Hämmer Electronics">` and a
  `<summary>`, then the file-scoped namespace.
- XML doc comments on every type and every member, private members included, no exceptions.
- `Nullable`, `ImplicitUsings` and `LangVersion latest` are enabled.
- New `using` directives go into `GlobalUsings.cs`, inside the existing `#pragma warning disable
  IDE0065` block, never at the top of a file. The editorconfig requires usings inside the namespace
  (`csharp_using_directive_placement=inside_namespace:warning`), which global usings cannot
  satisfy, that is what the pragma is for. Do not add other pragmas. The comment text in that block
  is German because Visual Studio generated it, leave it alone.
- Fields, properties, methods and events are always accessed with `this.` qualification
  (`dotnet_style_qualification_for_*` at severity `warning`). `Program` is static, so nothing in
  the current code needs it.
- `src/.editorconfig` also enforces braces everywhere, no multiple blank lines, four spaces, CRLF,
  UTF-8, file scoped namespaces, `System` usings sorted first and `IDE0005` as warning. Analyzer
  warnings are fixed, not silenced.

## Known quirks

Do not silently "clean up" these, they are existing behaviour:

- **The endless loop is the feature.** `Main` has no exit condition, `TestList` is never cleared
  and the added lists are never released. Adding a cancellation key, a size limit or a
  `Thread.Sleep` would defeat the purpose of the program.
- **The hardcoded string list.** Case 0 appends the same 140 element `List<string>` of the four
  strings `a346thcg`, `sdbvsbb`, `scascvsdvsdv` and `we7tbgwsb` over and over. It is unreadable on
  purpose and its only property that matters is its size. Do not refactor it into a loop or a
  constant, the four words are even in the ReSharper dictionary in
  `src/TestCPUAndRAMUser.sln.DotSettings`.
- **`Random.Next(0, 2)` and a switch with two cases.** The upper bound is exclusive, so the values
  are 0 and 1 and both cases are reachable. There is no `default` case and none is needed.
- **The file is read next to the executable, not in the current directory.** `ReadSampleFile` uses
  `AppContext.BaseDirectory` and `Path.Combine`. Before version 1.0.8.0 it used
  `Directory.GetCurrentDirectory() + "\\Test.txt"`, which threw a `FileNotFoundException` whenever
  the process was started with a working directory other than its own, which is exactly what the
  start menu shortcut of the installer does.
- **`Test.txt` and `License.txt` are `CopyToOutputDirectory=Always`.** Both have to end up next to
  the executable: `Test.txt` because the program reads it, `License.txt` because the `.iss`
  references `..\src\TestCPUAndRAMUser\License.txt` as its `LicenseFile`. There is a second
  `License.txt` in the repository root, they are two files with the same content.
- **The installer script is UTF-8 with BOM.** Inno Setup 6 only reads a script as UTF-8 if a BOM is
  present, otherwise it uses the system code page. Up to version 1.0.7.0 the file was Windows-1252
  without BOM, which produced a mangled publisher name as soon as anyone saved it as UTF-8 without
  BOM. Keep the BOM and keep CRLF.
- **`MyAppName` had a leading backslash.** Up to version 1.0.7.0 the `.iss` defined
  `#define MyAppName "\TestCPUAndRAMUser"`, so the wizard showed `\TestCPUAndRAMUser` and the
  target directory became `C:\Program Files\\TestCPUAndRAMUser`. Fixed in 1.0.8.0, do not
  reintroduce it.
- **The setup executable is not committed any more.** Up to version 1.0.8.0 it was tracked with
  `git add -f` against the `*.exe` rule of the `.gitignore`, which put about 2 MB per release into
  the history forever, and 26 MB from 1.0.8.0 on, because the publish became self contained. Since
  version 1.0.9.0 the file is untracked and goes to the GitHub release of the tag instead. The
  installers of the releases up to 1.0.8 are still in the history, do not try to rewrite that, it
  would move every existing tag.
- **AppVeyor badge without CI in the repository.** `README.md` links an AppVeyor build that is
  configured outside of this repository. There is no `.github` folder and no pipeline file here.
- **The readme is `README.md`**, uppercase, unlike the sibling repositories that use `Readme.md`.
  Renaming it would break the badge links that point at the raw file.
- **`src/TestCPUAndRAMUser.sln.DotSettings`** is tracked and holds nothing but a ReSharper user
  dictionary (`H_00E4mmer`, `scascvsdvsdv`, `sdbvsbb`, `tbgwsb`). Leave it alone.
- **`.gitattributes` sets `* text=auto`**, every rule of the Visual Studio template below it is
  commented out. There is no binary file in the repository that would need its own rule apart from
  the setup executable and the icon, which git detects on its own.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.8.0 (2026-08-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.8`, `1.0.7`, ...). The
   existing tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.
6. **Then** build the installer: run `Setup/build-setup-files.bat`, then compile
   `Setup/TestCPUAndRAMUser-Setup.iss` with `ISCC.exe`. In this order, because GitVersion takes the
   version from the tag. Building before tagging burns a prerelease version such as
   `1.0.9-1+Branch.master.Sha...` into the shipped executable.
7. Create the GitHub release for the tag and attach `Setup/TestCPUAndRAMUser-Setup.exe` to it. The
   installer is **not** committed, `.gitignore` excludes it and that is intended. With the GitHub
   CLI that is one command:

   ```powershell
   gh release create 1.0.9 Setup/TestCPUAndRAMUser-Setup.exe --title 1.0.9 --notes "..."
   ```

   `gh` is not installed on every machine. Without it, take the token the way `git push` does and
   talk to the REST API:

   ```powershell
   $c = "protocol=https`nhost=github.com`n`n" | git credential fill
   $tok = ($c | Select-String '^password=').ToString().Split('=',2)[1]
   ```

   Then `POST https://api.github.com/repos/SeppPenner/TestCPUAndRAMUser/releases` with
   `tag_name`, `name` and `body`, and upload the file to the `upload_url` of the answer with
   `Content-Type: application/octet-stream`. Never write the token into a file or into the chat.

The version in the `Changelog.md` has four parts (`1.0.9.0`), the tag has three (`1.0.9`) and
`MyAppVersion` in the `.iss` has four (`1.0.9.0`) and has to be updated by hand, it is the one
version number GitVersion does not manage.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release versions come from tags on exact commits, an amended commit leaves its tag pointing at a
  commit that no longer exists in the branch.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project files such as `.csproj` are **always English**, regardless
  of the language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor
  documentation. Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
