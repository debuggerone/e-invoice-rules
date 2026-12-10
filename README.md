# E-Invoice Rules

Available under AGPL-3.0-only or a separately negotiated [commercial license](COMMERCIAL-LICENSING.md) for the project’s own contributions.

Language-independent, versioned validation packages for electronic invoices. Runtime implementations (including .NET) live in separate repositories.

- `schemas/`: JSON Schema contracts for package manifests.
- `resources/validation-rules/`: manifests organized by standard and version.
- `resources/artifacts/`: redistributable upstream validation artifacts, organized by standard and version.
- `tests/conformance/`: shared invoice fixtures and expected validation results.

Manifests describe ordered validation steps and reference original XSD, Schematron, XSLT and supporting files. All package paths are repository-relative POSIX paths. Remote artifacts must be pinned by SHA-256 before use. Original third-party license terms remain applicable. Project-authored definitions, tools and synthetic fixtures are licensed under [AGPL-3.0-only](LICENSE). See [third-party materials](THIRD-PARTY.md) for the licensing of upstream and adapted files.

The versioned contracts cover all five ZUGFeRD 2.5.2 profiles and Peppol BIS Billing 3.0.22 invoice and credit note. Each runtime must materialize the required assets from the pinned sources. Candidate expectations and their provenance are recorded in `tests/conformance/manifest.json`.

The `allinvoice-legacy/2026-08-31` package retains the previously deployed
XRechnung 3.0.2 / EN 16931 and Factur-X ZF_250 validation resources and
profile mappings. Its manifest paths are relative to the accompanying
`resources/artifacts/allinvoice-legacy/2026-08-31/` directory. These pinned
resources preserve existing validation behavior for PHP consumers; the package
is independent of any particular runtime. Original upstream notices are kept
with each resource set.
