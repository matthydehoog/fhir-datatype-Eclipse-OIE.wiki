# Transformer and scripts

## FHIR XML with E4X (the default)

With *Transformer Format* on XML and *Strip Namespaces* on, the transformer works on plain FHIR XML. FHIR XML keeps values in the `value` attribute, so a path ends in `.@value`:

```javascript
var family = msg.name[0].family.@value.toString();
msg.gender.@value = 'female';

// A new element
msg.appendChild(<birthDate value="1980-01-01"/>);
```

You don't have to mind the FHIR element order: after the transformer the FHIR engine writes the message again, JSON or XML, in the order of the specification. So `birthDate` ends up after `gender`, wherever you appended it. An element that is not in the specification is refused with an error instead of being dropped.

The Message Trees tab shows the same: here a JSON Patient as inbound template, as FHIR XML with every value in `@value`:

[![The Message Trees tab of a source transformer with a JSON Patient as inbound template, shown as FHIR XML with @value attributes](images/fhir-message-tree-crop.png)](images/fhir-message-tree.png)

With *Strip Namespaces* off, E4X needs the FHIR namespace in every path.

## JSON in the transformer

Set *Transformer Format* to **JSON** on the inbound properties, and `msg` is a JavaScript object of the FHIR JSON, as in most FHIR tooling:

```javascript
var family = msg.name[0].family;
msg.gender = 'female';
msg.identifier = (msg.identifier || []).concat([{ system: 'http://example.org/mrn', value: '12345' }]);
```

- Messages can still come in as JSON or XML; XML is converted to JSON for the transformer.
- The outbound message is made from `msg` and written in the order of the specification, JSON or XML as set in *Output Format*. A misspelled element (`msg.gendr`) is refused with an error.
- **Decimals lose trailing zeros**: JavaScript turns `1.50` into the number `1.5`. In FHIR the number of decimals can carry meaning (precision), so keep *Transformer Format* on XML for messages where that matters.
- On the outbound properties, *Transformer Format* sets the format of the outbound template (`tmp`).
- In the Administrator, use a FHIR JSON message as the inbound template: converting an XML template to JSON needs the FHIR engine, which runs on the server only.

## Without a transformer

Without filter or transformer steps a message passes through unchanged, unless the output format differs from the input (JSON in, XML out or the other way round); then it is converted.

XML output after a transformer is always written again by the FHIR engine: XML comments and the transformer's formatting are not kept, and *Pretty Print* decides the layout.

## In scripts

`FhirTools` validates and converts in any script, for example an HTTP response:

```javascript
var FhirTools = Packages.com.mirth.connect.plugins.datatypes.fhir.FhirTools;

var result = FhirTools.validate(response.getMessage());
if (!result.isValid()) {
    logger.warn(result.summary());
}

var json = FhirTools.toJson(msg.toString()); // transformer XML to JSON
```

| Function | What it does |
| --- | --- |
| `FhirTools.validate(resource)` | Validates FHIR JSON or XML; returns a result with `isValid()`, `summary()`, `getProblems()` (errors and warnings) and `getIssues()` (all) |
| `FhirTools.validate(resource, requiredProfile, profilePackages)` | The same, against your own profile and packages (`;`-separated). Use `''` for profiles of the specification itself |
| `FhirTools.toJson(xml)` | FHIR XML, with or without the namespace, to JSON |
| `FhirTools.toXml(json)` | FHIR JSON to XML, with the FHIR namespace |

The functions use R4. For R4B or R5 add the version as the last argument: `FhirTools.validate(resource, requiredProfile, profilePackages, 'R5')`, `FhirTools.toJson(xml, 'R5')`, `FhirTools.toXml(json, 'R5')`.

`validate` and `toJson` accept FHIR XML with or without the namespace, so `msg.toString()` works in a transformer with *Strip Namespaces* on. Positions in the issues refer to the text you validated: for `msg.toString()` that is the transformer XML, not the message as it came in.

Ready-made snippets for all of this are in the reference list: see [[Code templates|Code-Templates]].

**Tip:** to keep a number in the channel map, store it as a string, for example `channelMap.put('count', String(issues.size()))`; a JavaScript number shows as `3.0` otherwise.
