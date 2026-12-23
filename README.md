# PackageGuard: dual-license SBOM URL repro

PackageGuard 2.15.0 writes an invalid CycloneDX SBOM for NuGet packages whose license is an SPDX expression such as `MS-PL OR Apache-2.0`.

The license itself is fixed in 2.15.0 (it is written as an `expression`, see
[#377](https://github.com/dennisdoomen/packageguard/pull/377)). The license
`externalReference` is not: its `url` still contains the unencoded expression, including spaces.

## Reproduce

```powershell
dotnet restore Repro
dotnet tool install PackageGuard --version 2.15.0 --tool-path .\tools
.\tools\packageguard . --sbom cyclonedx --sbom-output .\sbom.json
```

Then look at the `license` entry in `externalReferences` of `sbom.json`.

`Repro` references a single package, `CsvHelper` 30.0.1, which declares `MS-PL OR Apache-2.0`.

## Expected

Every `externalReferences[].url` in `sbom.json` is a valid RFC 3987 IRI-reference.

## Actual

```json
"externalReferences": [
  { "type": "vcs", "url": "https://github.com/JoshClose/CsvHelper" },
  { "type": "license", "url": "https://licenses.nuget.org/MS-PL OR Apache-2.0" }
]
```

Dependency-Track rejects the BOM with HTTP 400 (`Schema validation failed`):

```text
/components/27/externalReferences/1/url: does not match the iri-reference pattern must be a valid RFC 3987 IRI-reference
```

The CycloneDX 1.6 schema defines `externalReference.url` as an `iri-reference`, which does not allow spaces.

## Notes

- `global.json` only pins the SDK feature band; the project targets `net8.0`.
- The same expression written as `MS-PL%20OR%20Apache-2.0` would be a valid IRI-reference.
