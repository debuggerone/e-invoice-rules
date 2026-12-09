# Peppol BIS Billing 3.0.22 portable profile contract

`profile-contract.json` is the language-neutral definition of the invoice and credit-note profile identities, process, schema entry points and ordered rule steps. The adjacent lock files pin upstream sources and build tools. A runtime package is materialized from verified local assets; its concrete XSD and compiled XSLT hashes are recorded in the generated manifest. The compiled XSLT is derived output, not a byte-for-byte upstream release asset. Use the repository manifest schema and each artifact's applicable upstream terms; redistribution permission for Peppol artifacts remains under review.

Portable candidate fixtures and expectations for both Peppol syntaxes and all five ZUGFeRD profiles are in `tests/conformance/manifest.json`. They are explicitly unverified until native and independent reference replay. EUPL-derived CEN fixtures retain source attribution; project-authored synthetic samples contain no official ZUGFeRD XML.
