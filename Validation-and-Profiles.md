# Validation and profiles

The data type validates with [HAPI FHIR](https://hapifhir.io) against the chosen *FHIR Version* (R4, R4B or R5): structure, data types, cardinality, required elements, value set bindings and invariants. What happens to an invalid message is set with *Invalid Messages* (Reject or Accept) and *Invalid When* (Errors or Warnings); see [[Properties]].

A rejected message in the message browser: status ERROR, and the Errors tab lists every issue.

[![A rejected FHIR message in the message browser of the Web Administrator, with status ERROR and the validation issues in the Errors tab](images/fhir-message-rejected-crop.png)](images/fhir-message-rejected.png)

## Profiles and packages

Put the packages or files on the server and enter the folder in *Profile Packages*, for example `C:\fhir\profiles` or `/opt/oie/fhir/profiles`. A folder is read with its subfolders. Several files or folders are separated by `;`. Accepted:

- **FHIR packages** (`.tgz`) as downloaded from [packages.fhir.org](https://packages.fhir.org) or [simplifier.net](https://simplifier.net). Include every package a package depends on; the core package of the chosen version (such as `hl7.fhir.r4.core`) is built in. For the Dutch profiles: `nictiz.fhir.nl.r4.nl-core` and `nictiz.fhir.nl.r4.zib2020`.
- **Conformance resources**: StructureDefinition, ValueSet, CodeSystem, ConceptMap and NamingSystem files in JSON or XML.

**Same FHIR version.** Packages and profiles must be for the channel's *FHIR Version*. The `fhirVersions` of a package and the `fhirVersion` of a StructureDefinition are checked when the validator is built. An R4 package on an R5 channel is refused on every message until you fix the setting, with an error like:

```
Package nictiz.fhir.nl.r4.zib2020#0.12.1-beta.1 is for FHIR 4.0.1, but FHIR Version is R5 (5.0.0)
```

**Which profile.** A resource is validated against the profiles in its `meta.profile`. Set *Required Profile* to validate every message against one profile as well, for example `http://nictiz.nl/fhir/StructureDefinition/nl-core-Patient`. An unknown profile is an error.

**Changing the files.** Profiles are loaded once per combination of settings and kept in memory. From 1.8.0, redeploy the channel after adding, replacing or removing a package or file: the validator is built again with the new files, without restarting the service. Channels that keep running pick up the change within a minute. A change is noticed by the files' size and modification time, and by files added to or removed from the folder. Before 1.8.0, restart the OIE service.

[![Profile Packages, Required Profile, Unknown Code Systems, Allow Unknown Extensions and Terminology Server in the Set Data Types dialog](images/fhir-properties-profiles-crop.png)](images/fhir-properties-profiles.png)

## Codes and terminology

- *Unknown Code Systems* sets how codes from code systems the validator does not know (SNOMED CT, LOINC, …) are reported: as a warning by default.
- *Terminology Server* optionally names a FHIR terminology server for codes the validator cannot check offline.
- *Allow Unknown Extensions* (on by default) accepts extensions whose definition is unknown.

## Resource Types

*Resource Types* limits the resource types a connector accepts, for example `Patient, Observation, Bundle`. A message of another type is invalid with one error:

```
error Encounter: Resource type Encounter is not in Resource Types (Patient, Observation, Bundle)
```

- For a Bundle, every `Bundle.entry.resource` is checked too (also those of a Bundle inside an entry), so the list needs `Bundle` and the types of its entries. The error names the entry: `Bundle.entry[1].resource`.
- *Invalid Messages* decides what happens: *Reject* gives status ERROR (and HTTP `400` with an auto-generated response), *Accept* processes the message with `fhirValid` = `false` and the error in `fhirIssues` and `fhirOperationOutcome`.
- A refused message is not validated further. An accepted type is validated as without the property.
- The check also works with *Validate Inbound* off.
- Names are case-sensitive and may be separated by commas, semicolons or spaces. Contained resources are not checked. With *Process Batch* each entry is checked on its own.
- It is a check on the input, not a memory saving: the validator loads the whole specification whatever the list is.

## Outbound validation

*Validate Outbound* validates the message after the transformer. An invalid outbound message is always rejected: there is no later step to handle it, so *Accept* does not apply.

## Validating in scripts

`FhirTools.validate` validates any FHIR text in a script, for example an HTTP response, also against your own profiles. See [Transformer and scripts](Transformer-and-Scripts#in-scripts).
