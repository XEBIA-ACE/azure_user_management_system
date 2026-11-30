# Feature Specification: US-037

## User Scenarios & Testing
- **US-037**: Reports contain accurate headcounts of users in each status category.
- **US-037**: Report generation is completed within the established performance metrics.
- **US-037**: Statuses are correctly broken down into Active, Inactive, and Account Verification.

## Functional Requirements
- FR-001: The system must generate reports that accurately reflect headcounts of users in each status category, specifically Active, Inactive, and Account Verification, based on data retrieved from the Users table in the SQLite database.
- FR-002: Reports must be generated and made available within 5 seconds when queried, accommodating up to 1,000 registered users, thus meeting performance requirements.
- FR-003: User statuses in reports must be classified correctly into Active, Inactive, and Account Verification categories without overlap, based on their account_status and verification status in the database.

## Success Criteria
- **US-037-ac-1**: Reports contain accurate headcounts of users in each status category.
- **US-037-ac-2**: Report generation is completed within the established performance metrics.
- **US-037-ac-3**: Statuses are correctly broken down into Active, Inactive, and Account Verification.
- **IMPACT**: Verify accuracy of user headcount for each status category.
- **IMPACT**: Test report generation performance for compliance with established metrics.
- **IMPACT**: Check correct status breakdown in reports.

## Provenance
- **Policy version**: `ace-spec-format/v1`
- **Accepted impact analysis revision**: `1`
- **Accepted impact analysis**: `sha256:f104ba03c9058e606173debd0e641af10359ef92a20c828ed49adf74d8a648ee`
- **Repository baseline commit**: `181251f152ed628d33e05bf727eed591dc9a0794`