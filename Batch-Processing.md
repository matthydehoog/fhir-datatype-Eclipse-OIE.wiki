# Batch processing

By default a Bundle is one message. Turn on **Process Batch** in the source connector's settings to split it into one message per entry, for example a `batch` or `collection` Bundle of Observations.

With *Split Batch By: Bundle Entry* (the default) every `Bundle.entry.resource` becomes a separate message, in the format it came in (JSON or XML), and is validated and transformed on its own.

## Source map variables

Each message gets:

| Variable | Value |
| --- | --- |
| `fhirBundleType` | `Bundle.type`, for example `batch`, `transaction` or `collection` |
| `fhirBundleId` | `Bundle.id`, when the Bundle has one |
| `fhirEntryIndex` | Position of the entry in the Bundle: 0 for the first, as in `Bundle.entry[0]` |
| `fhirEntryCount` | Number of entries in the Bundle |
| `fhirEntryFullUrl` | The entry's `fullUrl`, when it has one |
| `fhirEntryRequestMethod` | The entry's `request.method` (`POST`, `PUT`, …), when it has one |
| `fhirEntryRequestUrl` | The entry's `request.url`, when it has one |

For example `$('fhirEntryRequestMethod')` in a transformer. The engine also adds its own `batchSequenceId` (1 for the first message).

## Good to know

- Entries without a resource (a `DELETE` in a transaction) give no message; `fhirEntryIndex` still counts them.
- A message that is not a Bundle stays one message. So does a message that cannot be read: validation then reports what is wrong with it.
- References between entries (`urn:uuid:` in a transaction) are not resolved: each resource is validated as it is.
- *Resource Types* is checked per entry.
- *Split Batch By: JavaScript* works as in the other data types: a script that reads from `reader` and returns the next message, or nothing at the end.

Without *Process Batch*, iterate over the entries in the transformer instead: see the *Iterate FHIR Bundle entries* template in [[Code templates|Code-Templates]].
