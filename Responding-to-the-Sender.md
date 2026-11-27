# Responding to the sender

A FHIR client expects an `OperationOutcome` back, and HTTP `400` when it sent something invalid. Set the source connector's **Response** to *Auto-generate (After source transformer)* (or *Before processing* / *Destinations completed*), and the data type answers with an `OperationOutcome`, in JSON or XML like the message that came in:

| Situation | OperationOutcome | HTTP status |
| --- | --- | --- |
| Rejected as invalid | Every error and warning, with its location and line/column | 400 |
| Accepted | The warnings (and errors, with *Invalid Messages: Accept*), or "The message was accepted." | 200 |
| Filtered | "The message was filtered and not processed further." | 200 |
| Any other error (for example in a transformer) | The error, with code `exception` | 500 |

## HTTP Listener settings

The HTTP status and content type are put in the channel map and the source map. Use them in the **HTTP Listener** settings:

| HTTP Listener setting | Value |
| --- | --- |
| Response Status Code | `${fhirHttpStatus}` |
| Response Content Type | `${fhirContentType}` (`application/fhir+json` or `application/fhir+xml`) |

Without these, the listener answers `500` for a rejected message instead of `400`, still with the OperationOutcome as the body.

The message browser shows the response that went back, in the Response tab of the message:

[![The Response tab of a message that an HTTP Listener rejected: status ERROR and the OperationOutcome sent back to the client](images/fhir-message-operationoutcome-crop.png)](images/fhir-message-operationoutcome.png)

## Your own response

To build your own response, use `$('fhirOperationOutcome')`, which is filled whenever inbound validation runs (see [Properties](Properties#connector-map)).
