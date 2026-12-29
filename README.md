# iKuai OpenAPI Docs

iKuai Route Docs with v4.x — v3.x expected to remain compatible without guarantee.

[中文说明](README.zh-CN.md)

## Files

- `openapi.json`: combined map of all extracted specifications, keyed by original YAML path.
- `openapi-catalog.json`: category and file catalog from the Redocly page.
- `openapi-summary.json`: extraction summary.
- `openapi_specs/`: individual OpenAPI JSON files split by category.

## Summary

- Specifications: 102
- Categories: 11
- Paths: 236
- Schemas: 1257

## Notes

The extracted specifications are kept as JSON for easier consumption by OpenAPI tooling. The combined `openapi.json` preserves the original document keys, while `openapi_specs/` provides one standalone JSON file per source specification.
