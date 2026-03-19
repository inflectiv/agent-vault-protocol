# Contributing to AVP

Thank you for your interest in contributing to the Agent Vault Protocol specification.

## How to Propose Changes

### Spec Changes

1. Open an issue using the **Spec Change** template describing:
   - Which section of the spec is affected
   - The problem with the current spec
   - Your proposed change
2. Discussion happens in the issue
3. If consensus is reached, submit a PR with the change
4. Changes to the spec require at least one maintainer review

### New Schemas

1. Ensure the schema is referenced in the spec document
2. Follow the existing naming convention: `kebab-case.schema.json`
3. Include a `$id` field with the schema URL
4. Include `title` and `description` fields

### Example Profiles

1. Place new profiles in the `examples/` directory
2. Ensure they validate against `schema/v1.0/profile.schema.json`
3. Include comments explaining the use case

## Style Guide

- The spec uses RFC 2119 keywords (MUST, SHOULD, MAY)
- Keep language precise and implementation-agnostic
- Include examples for non-obvious requirements
- Reference specific section numbers when cross-referencing

## Questions

If you have questions about the spec that aren't changes, open an issue using the **Question** template.

## Code of Conduct

Be respectful. Focus on the technical merits. We're all here to make AI agent security better.
