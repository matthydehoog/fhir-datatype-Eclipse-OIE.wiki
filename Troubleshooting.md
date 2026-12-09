# Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `java.lang.OutOfMemoryError: Java heap space` on the first message (for example while loading the UCUM units); the message stays at RECEIVED | OIE's default heap of 256 MB is too small for the validator | Put `-Xmx1g` (2 GB with R5 next to another version) in `conf/custom.vmoptions` and restart the service. See [Installation](Installation#memory) |
| Task Manager keeps showing the maximum memory | Java only gives memory back after a garbage collection, and an idle server hardly collects | Add `-XX:G1PeriodicGCInterval=60000` to `conf/custom.vmoptions` |
| The first message after a deploy is slow | The specification is loaded | Normal: a few seconds once, then tens of milliseconds per message |
| A destination fails with *Profile reference … has not been checked because it could not be found* | Every connector validates with its own properties; the destination has no *Profile Packages* | Turn off *Validate Inbound* on the destinations, or give them the same *Profile Packages*. See [[Properties]] |
| *Package … is for FHIR 4.0.1, but FHIR Version is R5 (5.0.0)* | The profile packages are for another FHIR version | Set *FHIR Version* to match the packages, or use packages for that version |
| Changed profile files are not used | Profiles are kept in memory | Redeploy the channel, or wait a minute (1.8.0 and later); before 1.8.0, restart the OIE service. See [Validation and Profiles](Validation-and-Profiles) |
| *Resource type … is not in Resource Types* | The message, or an entry of a Bundle, has a type not in *Resource Types* | Add the type (and `Bundle` for Bundles), or empty the property |
| *FHIR XML must not contain a DOCTYPE (DTD) declaration* | The XML has a `<!DOCTYPE …>` | By design: FHIR does not allow DTDs. See [[Security]] |
| An element is refused after the transformer | The element is not in the FHIR specification (often a typo) | Fix the name; elements are refused instead of silently dropped |
| A decimal like `1.50` comes out as `1.5` | *Transformer Format* JSON: JavaScript numbers lose trailing zeros | Use *Transformer Format* XML for messages where precision matters |
| The listener answers `500` for an invalid message | The HTTP Listener does not use the data type's status | Set *Response Status Code* to `${fhirHttpStatus}`. See [Responding to the sender](Responding-to-the-Sender) |
| The filter on `fhirValid` never runs for invalid messages | *Invalid Messages* is *Reject*, so the message ends as ERROR first | Set *Invalid Messages* to *Accept* |
| MCAL: *Error verifying entry "META-INF/MANIFEST.MF" in JAR file datatype-fhir-client.jar* | MCAL refuses self-signed jars | Use the OIE or BridgeLink launcher, or see [Installation](Installation#administrator-launchers) |
| No *FHIR Functions* in the web administrator's reference list | Plugins cannot add a category there yet | Import the code template library. See [Code templates](Code-Templates#web-administrator) |
| XML template cannot be converted to JSON in the Administrator | The conversion needs the FHIR engine, which runs on the server only | Use a FHIR JSON message as the inbound template |

## Behaviour to know

- **No transformer**: a message passes through unchanged, unless the output format differs from the input; then it is converted.
- **Element order**: output is always written by the FHIR engine in the order of the specification. XML comments and formatting are not kept.
- **Bundles** are one message, unless *Process Batch* is on (see [[Batch processing|Batch-Processing]]).
- **Accept on outbound** does not exist: an invalid outbound message is always rejected.

## Test messages

The repository's [`examples/`](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/tree/main/examples) folder has a valid and an invalid Patient, a transaction Bundle, and the 27 Patient examples from build.fhir.org in JSON and XML. Those are FHIR R6 examples: 25 are valid against R4, and 2 are rejected for elements that are new in R6.

Still stuck? Open an [issue](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/issues).
