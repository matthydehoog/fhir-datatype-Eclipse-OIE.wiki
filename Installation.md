# Installation

## Installing

1. Download `datatype-fhir-<version>.zip` from the [releases page](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/releases).
2. In the Administrator: *Settings > Extensions > Install Extension*, or unzip it into `<OIE_HOME>/extensions/`.
3. **Set the memory** (see below) if you haven't already.
4. Restart the OIE service.

Upgrading works the same way: install the new zip and restart the service.

**Size.** HAPI FHIR and its libraries make the zip about 117 MB, with the specifications of R4, R4B and R5 included. They sit in `extensions/datatype-fhir/lib/` and are loaded in the plugin's own class loader, so they never clash with the libraries OIE ships.

## Memory

> **OIE's default heap of 256 MB is not enough for validation.** The first message that needs the validator then fails with `java.lang.OutOfMemoryError: Java heap space` (for example while loading the UCUM units) and stays at RECEIVED. Set the heap before you deploy a FHIR channel.

Put these lines in `<OIE_HOME>/conf/custom.vmoptions`, each on its own line, and restart the service:

```
-Xmx1g
-XX:G1PeriodicGCInterval=60000
```

- `-Xmx1g` gives the server 1 GB. Use 2 GB if channels use R5 next to another version, or large profile packages.
- `-XX:G1PeriodicGCInterval=60000` lets an idle server collect once a minute and give memory back to Windows. Without it, Task Manager keeps showing the maximum.
- Don't edit `oieserver.vmoptions` or `oieservice.vmoptions`: both include `conf/custom.vmoptions`, so the settings apply to the service and to `oieserver` alike.
- The default `-Xmx256m` is in `conf/base_includes.vmoptions` in OIE 4.6.0 and 4.7.0 alike. A new or upgraded 4.7.0 server whose `custom.vmoptions` has no `-Xmx` line needs it too.

**How much the validator uses.** The specification is loaded once per FHIR version in use: about 130 MB of heap for R4 and 300 MB for R5, more with large profile packages. Value sets and code systems are only read when a message needs them (since 1.5.1). Channels that use the same version share it.

**When memory is released.** When no deployed channel uses a version any more, it is released right after the deploy or undeploy. Validators used only from scripts (`FhirTools`) or by other plugins are released 15 minutes after their last use.

**Speed.** Loading starts when the channel is deployed. The first validation after a deploy takes a few seconds; after that a message takes tens of milliseconds.

## Administrator launchers

Since 1.6.2 the plugin's jars are signed with a self-signed X Connections code-signing certificate.

- **The Open Integration Engine launcher and the BridgeLink launcher** don't check jar signatures and load the plugin as it is. We advise using one of these.
- **The Mirth Connect Administrator Launcher (MCAL)** only trusts NextGen's certificates and those of a public certificate authority. It refuses the plugin with:

  ```
  Error verifying entry "META-INF/MANIFEST.MF" in JAR file datatype-fhir-client.jar
  ```

  To use MCAL anyway, add this line to `launcher.vmoptions` in the MCAL folder (by default `C:\Program Files\Mirth Connect Administrator Launcher`; editing it needs administrator rights) and restart MCAL:

  ```
  -Dallow-self-signed
  ```

  Starting MCAL with `--allow-self-signed` (or `-k`) does the same. MCAL then accepts any self-signed jar from any server, so only do this on machines that connect to servers you trust. Versions before 1.6.2 are unsigned and fail in MCAL even with this option.

## Building from source

JDK 17 and Maven. The engine jars (`com.mirth.connect:*:4.6.0`) must be in the local Maven repository: `bash .github/scripts/install-oie-jars.sh 4.6.0` puts them there. Then:

```bash
mvn package
```

The result is `target/datatype-fhir-<version>.zip`. The plugin jars target Java 11; the FHIR engine needs Java 17 (HAPI FHIR 8), which OIE ships with. See the [development guide](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/blob/main/docs/development.md) for the architecture, testing and releasing.
