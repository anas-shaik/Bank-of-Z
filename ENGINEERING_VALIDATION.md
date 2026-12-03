# Engineering Contribution and Validation Guidelines

## Purpose

These proposed guidelines support reliable, maintainable,
and reviewable contributions to the Bank-of-Z project.

## Contribution Requirements

- Identify a specific engineering problem.
- Review existing issues and pull requests.
- Keep changes focused and independently reviewable.
- Preserve existing functionality and licensing.
- Document the rationale for each modification.

## COBOL Validation

When modifying COBOL source code:

- Review program structure and data declarations.
- Verify input and output record compatibility.
- Review numeric precision and error handling.
- Compile using an appropriate supported COBOL compiler.
- Execute relevant tests in a compatible environment.
- Document any mainframe-specific validation limitations.

## Security Requirements

- Never commit credentials or authentication tokens.
- Review dependency changes for security implications.
- Avoid unnecessary permissions.
- Use isolated environments for untrusted code execution.

## Pull Request Checklist

- [ ] Engineering problem documented.
- [ ] Existing contributions reviewed.
- [ ] Changes independently reviewable.
- [ ] Relevant validation completed or limitations recorded.
- [ ] Security implications reviewed.
- [ ] AI assistance disclosed where applicable.
- [ ] Human review requested.

## Merge Requirements

Pull requests should be reviewed before merging.
Failed or incomplete validation must be reported accurately.

These proposed guidelines supplement existing project
documentation and do not override maintainer policies.
