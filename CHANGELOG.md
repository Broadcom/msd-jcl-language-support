# Change Log

All notable changes to the JCL Language Support extension are documented in this file.

## 3.2.0 (2026-12-17)

#### Added

- Resolution of INCLUDE members and cataloged procedures, using JCLLIB libraries or PROCLIB libraries
- Automatic reanalysis when a referenced member changes in Zowe Explorer
- Hyperlinks for PDS data sets, JCLLIB libraries, and INCLUDE members
- Hover and Find All References support
- `jcl.proclist` setting to define PROCLIBs to search
- `jcl.zoweProfile` setting to choose the Zowe profile for files not opened from Zowe Explorer
- `jcl.systemSymbols` setting to define z/OS system symbols and their values
- `jcl.analysis-mode` setting to enable and disable syntax and semantic checks
- IBM037, IBM1146, and IBM1047 charsets for the `jcl.pseudoCharset` setting
- Command to clear the cache and reanalyze all open JCL documents
- Validation for programmer name length, data set name length, and parameter nesting levels

#### Fixed

- Hover over hyperlinks
- Opening PDS members that Zowe Explorer lists with a file extension, such as `.jcl`
- Go to Definition when the cursor is right after a name
- Code folding of in-stream data
- Syntax highlighting of IF statements
- Parsing of IF relational operators, line continuations, and the UNIT and LINES subparameters
- CLASS parameter validation for JOB and OUTPUT statements
- Toggle line comment and uncomment commands
- Updated dependencies to fix vulnerabilities

#### Changed

- Hyperlinks now use the Zowe Explorer profile of the document, and resolve data set names built from symbols
- IBM1047 is now the default charset for the `jcl.pseudoCharset` setting
- Readme update

## 3.1.0 (2026-08-26)

#### Added

- Outline view and breadcrumbs
- Code folding
- Hyperlinks for sequential data sets
- Resolution of variables that are defined in the code
- Contrasting color tone for ignored statements after a null statement
- Syntax check for statement names and basic rules
- Language server integration

#### Fixed

- Improved syntax highlighting and coloring

#### Changed

- Readme update

## 3.0.1 (2025-07-21)

#### Changed

- Readme update

## 3.0.0 (2025-06-13)

#### Added

- Added basic data set and USS path navigation with Zowe Explorer
- Added automatic JCL language detection

#### Changed

- Removed JCLCheck support
- Removed ability to lint JCL by manually saving
- Removed ability to lint JCL by issuing a command

## 2.0.0 (2024-04-30)

- Added support for Zowe V2

## 1.0.1 (2021-09-22)

- Updated packages fixing vulnerabilities

## 1.0.0 (2020-10-29)

- Add support for base profiles
- Add support for SSO and Token Login via Zowe API Mediation Layer
- Add the Common Reports to the markdown report generator
- Fix incorrect parsing of empty inline DDs and multiline EXEC statements

## 0.1.0 (2020-06-22)

- Initial release
- Add the ability to lint JCL by issuing a command
- Add the ability to lint JCL by manually saving
- Add the ability to generate JCLCheck reports
- Add the ability to use JCL snippets
