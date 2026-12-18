# Index Dynamics 365 metadata and embedded X++

A metadata directory can contain both application objects and unrelated XML. The extractor selects supported Dynamics 365 Finance and Operations objects by their XML root and preserves line numbers from the original document.

## How it works

It indexes embedded X++ methods, connects service operations to their classes, and resolves references only when the selected metadata identifies a unique target. Calls through inferred types, macros and runtime extensions remain outside the resolver.

## Where to look

- [graphify/extractors/d365_xpp.py](graphify/extractors/d365_xpp.py)
- [tests/test_d365_xpp_extractor.py](tests/test_d365_xpp_extractor.py)
- [README.md](README.md)

## Review focus

Review the file collector and watch mode together so content detection stays consistent across both paths.

## Suggested verification

Extract a directory containing an AxClass, an AxService and unrelated XML. Confirm the service link and XML line numbers, then introduce a second target with the same name and check that the link stays unresolved.

## Scope

Branch **feat/d365-xpp-metadata** at ab7dd25e7d7d. This draft is scoped to the existing personal fork. The documentation commit leaves the implementation unchanged.

The review notes describe the saved revision. Application tests and deployment checks remain pending.
