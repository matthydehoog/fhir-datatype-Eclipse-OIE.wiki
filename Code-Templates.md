# Code templates

The data type adds a **FHIR Functions** category to the reference list of the script editors (since 1.2.0). It holds 16 ready-made snippets: validating and converting with `FhirTools`, reading the result of the inbound validation, and E4X patterns for FHIR XML. In the Swing Administrator they come with the plugin; there is nothing to import.

<img width="918" height="615" alt="The FHIR Functions library with its 16 templates" src="https://github.com/user-attachments/assets/eb2b330c-db00-42c3-b128-cf673f2a987e" />

## Using them

1. Open a script: a JavaScript filter rule or transformer step, a response transformer, or a deploy, undeploy, preprocessor or postprocessor script.
2. On the right of the editor, open the **Reference** tab and choose the category **FHIR Functions**.
3. Hover over a template to read what it does.
4. Drag the template into the script. Its code is inserted where you drop it.
5. Adapt the code where needed (see below), save and deploy the channel.

The list only shows the templates that fit the script:

| Templates | Shown in |
| --- | --- |
| `FhirTools` (validate, convert) | Every script |
| Validation variables | Connector scripts: source and destination filters and transformers, response transformers |
| E4X on FHIR XML | Filters and transformers, where `msg` is the message |

These are drag-and-drop templates: they insert code once and are never added to your scripts the way function templates from a code template library are.

## FhirTools

The templates start with `var FhirTools = Packages.com.mirth.connect.plugins.datatypes.fhir.FhirTools;`; declare it once per script.

| Template | Adapt |
| --- | --- |
| Validate FHIR resource | Validate something else than `msg`, for example `FhirTools.validate(response.getMessage())` |
| Validate FHIR resource against a profile | The canonical URL of the profile, and the folders or files with your profiles, separated by `;`. Use `''` for profiles of the specification itself |
| Read FHIR validation issues | Each issue is a map with `severity`, `location`, `line`, `column`, `message` and `messageId` |
| Convert FHIR XML to JSON | Nothing; XML with or without the FHIR namespace is accepted |
| Convert FHIR JSON to XML | Provide `json`. The result has the FHIR namespace; mind that if you parse it with `new XML(...)` |

## Validation variables

| Template | Code | Value |
| --- | --- | --- |
| Is the FHIR message valid | `$('fhirValid')` | `true` or `false` |
| Get FHIR issue count | `$('fhirIssueCount')` | Number of errors and warnings |
| Get FHIR issues | `$('fhirIssues')` | One line per error and warning |
| Get FHIR OperationOutcome | `$('fhirOperationOutcome')` | The issues as an `OperationOutcome` (JSON) |
| Filter out invalid FHIR messages | A filter rule on `$('fhirValid')` | Logs the issues and filters the message |

The filter template only makes sense with *Invalid Messages* on *Accept*: with *Reject*, an invalid message ends as ERROR before the filter runs.

## E4X on FHIR XML

These assume *Strip Namespaces* is on (the default).

| Template | Code |
| --- | --- |
| Read a FHIR value | `msg.name[0].family.@value.toString()` |
| Set a FHIR value | `msg.gender.@value = 'female';` |
| Add a FHIR element | `msg.appendChild(<birthDate value="1980-01-01"/>);` |
| Iterate FHIR Bundle entries | `for each (var entry in msg.entry)` with `entry.resource.children()[0]`; `localName()` gives the type |
| Find a FHIR coding by system | `msg.code.coding.(system.@value == 'http://loinc.org').code.@value` |
| Find a FHIR extension by URL | `msg.extension.(@url == '...')`, then for example `.valueString.@value` |

## Web administrator

The web administrator's reference list has no way yet for plugins to add a category ([gibson9583/oie-web-client#81](https://github.com/gibson9583/oie-web-client/issues/81)). It does show code template libraries, so the same templates are available as a library:

1. Open **Code Templates** and click **Import Libraries**.
2. Select [`examples/fhir-functions-code-templates.xml`](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/blob/main/examples/fhir-functions-code-templates.xml) from the repository.
3. In a script editor's **Reference** panel, choose the category **FHIR Functions**.

The imported library on the Code Templates page:

[![The Code Templates page of the Web Administrator with the library FHIR Functions and the template Validate FHIR resource opened](images/fhir-code-templates-crop.png)](images/fhir-code-templates.png)

And its templates in the Reference panel of a transformer step:

[![The Reference tab of a transformer step in the Web Administrator, with Category FHIR Functions and its templates](images/fhir-webadmin-reference-crop.png)](images/fhir-webadmin-reference.png)

The library includes all channels, because the web administrator only lists libraries that apply to the channel; its drag-and-drop templates still add nothing to the scripts. You don't need it in the Swing Administrator, where it would show the templates a second time.

More detail: the [code templates guide](https://github.com/matthydehoog/fhir-datatype-Eclipse-OIE/blob/main/docs/code-templates.md).
