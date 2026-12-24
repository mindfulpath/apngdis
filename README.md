# apngdis

A command-line APNG disassembler.

An imitation of Max Stepin’s [apngdis](https://sourceforge.net/projects/apngdis/), with the same arguments and many of the same messages. Written in pure Java using Alex Dupre’s [fork of PNGJ](https://github.com/alexdupre/pngj) to compress frames in parallel and preserve the chunks needed for accurate color.

## Usage

```sh
apngdis anim.png [name]
```

where `anim.png` is the APNG file and `name` is the optional filename prefix for the extracted frames (defaults to `apngframe`). Each animation frame is written as `<name><N>.png` along with a `<name><N>.txt` file containing its frame delay (`delay=num/den`). If the APNG contains an extra default still image, it is written as frame `0`.

## Running with Java

If you have Java 11 or newer installed and downloaded (or built) `apngdis.jar`:

```sh
java -jar /path/to/apngdis.jar anim.png [name]
```

For convenience in bash/zsh, add an alias to your shell profile:

```sh
alias apngdis='java -jar /path/to/apngdis.jar'
```

## Building from Source

The project includes the Maven Wrapper (`mvnw` / `mvnw.cmd`), so Maven does not need to be installed separately.

### Runnable JAR (requires JDK 11+)

On Linux/macOS:

```sh
./mvnw package
```

On Windows:

```powershell
.\mvnw.cmd package
```

This creates a self-contained runnable JAR at `target/apngdis.jar`.

### Native Executable (requires GraalVM 21+)

To compile a standalone native binary that does not require Java at runtime:

On Linux/macOS:

```sh
./mvnw -Pnative package
```

On Windows:

```powershell
.\mvnw.cmd -Pnative package
```

This outputs `target/apngdis` (or `target/apngdis.exe` on Windows).

### Prebuilt Releases

Pushing a version tag (for example, `git tag v1.0.0 && git push origin v1.0.0`) runs the GitHub Actions workflow in `.github/workflows/release.yml`, which builds and attaches `apngdis.jar` and native binaries for Linux, macOS, and Windows to a GitHub Release.

## License

Apache 2.0
