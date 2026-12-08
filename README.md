# E-Invoice Rules

Language-independent, versioned validation packages for electronic invoices. Runtime implementations (including .NET) live in separate repositories.

- `schemas/`: JSON Schema contracts for package manifests.
- `resources/validation-rules/`: manifests organized by standard and version.
- `resources/artifacts/`: redistributable upstream validation artifacts, organized by standard and version.
- `tests/conformance/`: shared invoice fixtures and expected validation results.

Manifests describe ordered validation steps and reference original XSD, Schematron, XSLT and supporting files. Do not translate upstream business rules into runtime-specific code. All package paths are repository-relative POSIX paths. Remote artifacts must be pinned by SHA-256 before use; do not redistribute artifacts without verified permission. Original third-party license terms remain applicable. Project-authored definitions are intended to be Apache-2.0; the full license text must be added before release.

Initial scope: ZUGFeRD and Peppol BIS Billing. No production-ready rule packages are included in the initial scaffold.
