# Collection of DICOM RDF use cases

Existing [dicom-sr use cases](https://build.fhir.org/ig/HL7/dicom-sr/background.html#use-cases) seem to include:
#. [Generate Observation for DICOM SR](https://build.fhir.org/ig/HL7/dicom-sr/background.html#use-case-1-extracting-imaging-results-for-use-in-reporting)
#. [Generate Observation for DICOM SR](https://build.fhir.org/ig/HL7/dicom-sr/background.html#use-case-1-extracting-imaging-results-for-fhircast-content-sharing)


### terms

term | definition
-- | --
PACS | [picture archiving and communication systems](https://en.wikipedia.org/wiki/Picture_archiving_and_communication_system)
DICOM SR | Digital Imaging and Communications in Medicine Structured Report
DICOM in FHIR | the portion of DICOM that can be expressed in FHIR
DICOM-only | the portion of DICOM that cannot be expressed in FHIR


## FHIR-SPARQL use case

A corpus of patients have DiagnosticReports have [codes](https://build.fhir.org/diagnosticreport#ae) for (alternatively, could look in the Observations referenced in [DiagnosticReports.result](https://build.fhir.org/diagnosticreport#am) or [DiagnosticReports.supportingInfo](https://build.fhir.org/diagnosticreport#apb)) for [Idiopathic pulmonary fibrosis 700250006](https://www.findacode.com/snomed/700250006--idiopathic-pulmonary-fibrosis.html). A retrospective clinical decision support tool is making sure that all of those patients either got a follow-up procedure @@what's a good procedure code?@@ or a notation waving it.


## DICOM in FHIR plus environmental data use case

The same corpus above is being joined with EPA data documenting releases of irritants from nearby chemical factories to see if there's a strong safety signal.

## DICOM-only plus environmental data use case

@@I don't know what's in DICOM-only. idea? -- ericP@@