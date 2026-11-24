# FHIR Data Type for Open Integration Engine

An HL7 FHIR data type for [Eclipse Open Integration Engine](https://github.com/OpenIntegrationEngine) (OIE, a fork of Mirth Connect). Choose **FHIR** as a connector's data type and OIE reads, validates, transforms and writes FHIR messages.

<img width="1641" height="722" alt="Set Data Types: FHIR as the data type of the source and destinations" src="https://github.com/user-attachments/assets/4543f108-2e8b-4dec-bb63-bb3052fd17c7" />

## What it does

- **FHIR JSON and FHIR XML in**: the format is detected per message.
- **FHIR XML in the transformer** (E4X), optionally without the FHIR namespace: `msg.name.family.@value`. Or a **JavaScript object** of the FHIR JSON, if you prefer.
- **FHIR JSON or FHIR XML out**, chosen per connector.
- **Validation** with [HAPI FHIR](https://hapifhir.io) against FHIR R4, R4B or R5 and your own profiles and packages (for example Nictiz zib2020 / nl-core): structure, data types, cardinality, required elements, value set bindings and invariants.
- **Invalid messages** are rejected (status ERROR) or accepted with the issues in the connector map, per connector.
- **Responses**: an `OperationOutcome` back to the sender, with HTTP `400` for an invalid message.
- **Batch processing**: a Bundle can be split into one message per entry, each validated on its own.
- **Code templates**: 16 drag-and-drop snippets in the script editors' reference list.

| FHIR version | Specification |
| --- | --- |
| R4 | 4.0.1 (the default) |
| R4B | 4.3.0 |
| R5 | 5.0.0 |

The version is chosen per connector with *FHIR Version*. Channels saved with an earlier version of the plugin keep R4.

## Wiki pages

- [[Installation]]: installing, memory (read this before your first FHIR channel), Administrator launchers
- [[Properties]]: every data type property and the connector map variables
- [[Validation and profiles|Validation-and-Profiles]]: profiles, packages, Required Profile, Resource Types
- [[Transformer and scripts|Transformer-and-Scripts]]: FHIR XML with E4X, JSON in the transformer, `FhirTools`
- [[Code templates|Code-Templates]]: the *FHIR Functions* reference list, also in the web administrator
- [[Batch processing|Batch-Processing]]: one message per Bundle entry
- [[Responding to the sender|Responding-to-the-Sender]]: OperationOutcome and HTTP status codes
- [[Security]]: XML External Entities (XXE) and the DOCTYPE check
- [[Troubleshooting]]: common errors and behaviour to know

## Versions

Downloads and release notes are on the [releases page](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/releases). Every push and pull request is built and tested against OIE 4.6.0 and 4.7.0, including a smoke test in a running engine.

## More

- [README](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE#readme), the [code templates guide](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/blob/main/docs/code-templates.md) and the [development guide](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/blob/main/docs/development.md), kept with the source
- [Issues](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/issues): questions, bugs and feature requests
- Training: the free online course [FHIR Data Type for Eclipse OIE](https://eclipse-oie.moodiy.cloud/course/view.php?id=9) at the Academy for Eclipse OIE, with 17 hands-on exercises and a final test

<img width="600" alt="Course card: FHIR Data Type for Eclipse OIE" src="https://github.com/user-attachments/assets/ca8c113a-bcf3-44f0-8e9b-481e5828b860" />

License: [Mozilla Public License 2.0](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/blob/main/LICENSE). HAPI FHIR is licensed under the Apache License 2.0.
