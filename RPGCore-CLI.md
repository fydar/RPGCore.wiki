`RPGCore.CLI` is a command line tool that enables building, formating and otherwise modifying `.bproj` and `.bpkg`'s.

## Installation

Run the following command to install `RPGCore.CLI`:

```bash
dotnet tool install -g RPGCore.CLI
```

This will allow the `rpgcore` command to be available globally via the command line.

## Commands

### Build

Builds any `.bproj`'s at the current directory.

#### Usage

```bash
rpgcore build
```

### Format

Formats any `.bproj`'s at the current directory. `.bproj`'s are XML text files; however convention allows for additional spacing between proerty section.

#### Usage

```bash
rpgcore format
```

#### Example

The `.bproj` file containing the XML shown below will be formatted with additional spacing between property sections.

```xml
<Project>
  <Properties><Name>Tutorial</Name>
  <Version>0.1.0</Version></Properties>
  <!-- Comments -->
  <Builds>
    <BuildTarget name="Client/Tools"><Exclude filename="*.png" />
    </BuildTarget>
  </Builds>
</Project>
```

Below is the formatted XML document.

```xml
<Project>

  <Properties>
    <Name>Tutorial</Name>
    <Version>0.1.0</Version>
  </Properties>

  <!-- Comments -->
  <Builds>

    <BuildTarget name="Client/Tools">
      <Exclude filename="*.png" />
    </BuildTarget>

  </Builds>

</Project>
```

## Opening `.bpkg` files

If you would like to be able to open `.bpkg` files, you can tell your OS to open them like compressed folders.

### Windows

Open up Command Prompt as Administrator and run the following command:

```bash
assoc .bpkg=CompressedFolder
```
