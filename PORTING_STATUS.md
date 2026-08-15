# Psychedelicraft 26.2 port status

This is an incomplete source-level port based on the upstream `1.21.5` branch.
It is **not** a playable build yet.

## Applied migration groundwork

- Minecraft target changed to 26.2.
- Fabric Loader changed to 0.19.3.
- Fabric API changed to 0.157.0+26.2.
- Java toolchain changed to Java 25.
- Loom changed to 1.17.19.
- Kirin changed to 1.22.0+26.2.
- Fabwork changed to its latest available 26.1 build (1.4.1+26.1).
- Legacy Yarn mappings declaration removed for the unobfuscated 26.2 toolchain.
- Unsupported TLA recipe-viewer integration temporarily excluded because no 26.2 release exists.
- Metadata dependency range changed to 26.2 only.

## Current blocker

The 26.2 Minecraft development dependencies could not be downloaded inside the
restricted build environment, so compilation never reached the Java source and
no valid mod JAR was produced. The next step is to run `gradle compileJava` in a
normal networked Java 25 development environment and migrate the resulting API,
Mixin, rendering, registration, and resource errors.

Do not distribute this package as a completed port.
