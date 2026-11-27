# Properties

Set the data type of a connector to **FHIR** and click *Properties* next to it.

[![The inbound FHIR properties of the source connector in the Set Data Types dialog of the Web Administrator](images/fhir-set-data-types-inbound.png)](images/fhir-set-data-types.png)

The inbound properties of the source connector in the Web Administrator. Click the image for the whole *Set Data Types* dialog.

| Property | Default | What it does |
| --- | --- | --- |
| FHIR Version | R4 | The FHIR version of the messages: R4, R4B or R5. Used for validation and for converting between JSON and XML; profile packages must be for the same version |
| Resource Types | empty | The resource types the connector accepts, for example `Patient, Observation, Bundle`. Empty accepts every type (see [Validation and profiles](Validation-and-Profiles)) |
| Transformer Format | XML | What the transformer works on: FHIR XML with E4X, or a JavaScript object of the FHIR JSON (see [Transformer and scripts](Transformer-and-Scripts)) |
| Strip Namespaces | on | With Transformer Format XML: removes the FHIR namespace from the transformer XML (the XHTML namespace of `text.div` stays) and puts it back afterwards |
| Output Format | JSON | FHIR JSON or FHIR XML for the outbound message, written by the FHIR engine in the element order of the specification |
| Pretty Print | on | Indents JSON and XML created by the FHIR engine |
| Validate Inbound | on | Validates every inbound message |
| Validate Outbound | off | Validates the outbound message after the transformer; an invalid one is always rejected |
| Invalid Messages | Reject | *Reject*: status ERROR with the issues. *Accept*: processed normally, issues in the connector map |
| Invalid When | Errors | *Errors*, or *Warnings* to treat warnings as invalid too |
| Profile Packages | empty | Files or folders on the server with profiles, separated by `;` |
| Required Profile | empty | Canonical URL every message must conform to, in addition to its `meta.profile` |
| Unknown Code Systems | Warning | How codes from code systems the validator does not know (SNOMED CT, LOINC, …) are reported |
| Allow Unknown Extensions | on | Accept extensions whose definition is unknown |
| Terminology Server | empty | Optional FHIR terminology server for codes the validator cannot check offline |
| Split Batch By (Batch) | Bundle Entry | *Bundle Entry*: every `Bundle.entry.resource` is one message. *JavaScript*: your own splitter. Only used with *Process Batch* on (see [Batch processing](Batch-Processing)) |

Further down in the same dialog, the format and validation properties:

[![Transformer Format, Output Format, Pretty Print, Validate Inbound, Validate Outbound and Invalid Messages in the Set Data Types dialog](images/fhir-properties-validation-crop.png)](images/fhir-properties-validation.png)

## Every connector validates with its own properties

A destination with data type FHIR validates the message again, with the settings of **its own** inbound properties, not those of the source. With the defaults it validates without your *Profile Packages*, so a message with `meta.profile` set fails there with:

```
Profile reference … has not been checked because it could not be found
```

Turn off *Validate Inbound* on the destinations: the source has already validated the message. If a destination must validate, give it the same *Profile Packages* (and *Required Profile*) as the source.

## Connector map

Inbound validation sets these variables, also when invalid messages are accepted:

| Variable | Value |
| --- | --- |
| `fhirValid` | `true` or `false` |
| `fhirIssueCount` | Number of errors and warnings |
| `fhirIssues` | One line per issue: `error Patient.gender (line 1, column 39): ...` |
| `fhirOperationOutcome` | The issues as a FHIR `OperationOutcome` resource (JSON), ready to return to the sender |
| `mirth_type` | Resource type, for example `Patient` or `Bundle` |
| `mirth_version` | The *FHIR Version*: `R4`, `R4B` or `R5` |

The variables in the message browser's Mappings tab, for a rejected Patient with four issues:

[![The Mappings tab of a rejected message, with fhirIssueCount, fhirIssues and fhirOperationOutcome in the connector map](images/fhir-message-variables-crop.png)](images/fhir-message-variables.png)

For example, a source filter that only lets valid messages through, with *Invalid Messages* on *Accept*:

```javascript
if ($('fhirValid') == false) {
    logger.warn('Invalid FHIR message:\n' + $('fhirIssues'));
    return false;
}
return true;
```

With *Reject*, an invalid message ends as ERROR before the filter runs.
