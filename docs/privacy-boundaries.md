# Privacy & Boundaries

AI Tool Discovery Gate should be designed to minimize sensitive data exposure.

## Public-safe concept boundaries

This repository does not include:

- private catalog URLs,
- internal system names,
- tenant-specific access patterns,
- credentials,
- proprietary inventory data,
- source-specific implementation secrets.

## Product boundaries

An implementation should:

- store only the metadata needed for decision support,
- avoid collecting secrets, tokens, private prompts, or confidential payloads,
- classify sources by sensitivity,
- respect source access controls,
- record extraction failures without bypassing policy,
- separate discovery evidence from approval decisions.

## External candidates

External candidates discovered through public catalogs or repositories should be treated as untrusted until reviewed through the organization's security and procurement processes.
