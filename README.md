<div id="header" align="center">

[![GitHub issues](https://img.shields.io/github/issues-raw/BroadcomMFD/jcl-language-support?style=flat-square)](https://github.com/BroadcomMFD/jcl-language-support/issues)
[![Code4z community](https://img.shields.io/badge/Code4z-community-cc092f)](https://community.broadcom.com/communities/communityhomeblogs?CommunityKey=dd330383-b0e6-436f-beb4-fbefaf77eae2)
[![Code4z marketplace](https://img.shields.io/badge/Code4z-marketplace-cc092f)](https://marketplace.visualstudio.com/search?term=code4z&target=VSCode)

</div>

# JCL Language Support

JCL Language Support enhances the JCL programming experience of your IDE. The extension leverages the language server protocol to provide snippets, syntax highlighting and coloring. JCL Language Support is available as a VS Code extension.

Any file that contains a jobcard or that uses the extension `.jcl` or `.cntl` is recognized as a JCL file.

<img align="left" alt="This extension is part of the Code4z experience" width="80" height="82" src="https://raw.githubusercontent.com/BroadcomMFD/code4z/refs/heads/main/icon5.png" />

JCL Language Support is part of the [Code4z](https://techdocs.broadcom.com/code4z) experience from Broadcom, which offers a modern experience for mainframe application developers. To get started with Code4z, check out our foundational [extension pack](https://marketplace.visualstudio.com/items?itemName=broadcomMFD.code4z-extension-pack).

<br />

## Address Software Requirements

There are no client or server-side software requirements for JCL Language Support.

## Integrate with Zowe Explorer and JCL Check

Integrate this extension with [Zowe Explorer](https://marketplace.visualstudio.com/items?itemName=Zowe.vscode-extension-for-zowe) and set up a Zowe profile to enable hyperlinks in your JCL code and dependency support for include files and procedure libraries. You can also use Zowe Explorer to submit jobs, and to access your mainframe data sets that contain JCL directly from VS Code.

If you use [JCLCheck™ Workload Automation](https://techdocs.broadcom.com/jclcheck), we also recommend that you install the [JCL Check extension for VS Code](https://marketplace.visualstudio.com/items?itemName=broadcomMFD.jcl-check-support). The JCL Check extension enables you to generate reports in VS Code through the JCLCheck REST API.

<div align="center">
<a href="https://www.openmainframeproject.org/all-projects/zowe/conformance"><img alt="This extension is Zowe v3 conformant" src="https://artwork.openmainframeproject.org/other/zowe-conformant/zowev3/explorer-vs-code/color/zowe-conformant-zowev3-explorer-vs-code-color.png" width=208 height=156 /></a>
</div>

## LSP Features

JCL Language Support provides the following JCL syntax awareness features:

### Syntax Highlighting and Coloring

The extension enables syntax highlighting for JCL code. Contrasting colors are used in displayed code for ease of identifying and distinguishing name fields, statements, parameters, commands, variables, and comments. 

Statements that are ignored because they follow a null statement are colored in a darker tone.

### Syntax and Semantic Check

JCL Language Support checks for errors in names of statements, column limits, statement syntax, and parameter values. It also checks how symbols, procedures, INCLUDE members, and overrides are used. 

To disable syntax and semantic checks, open the JCL Language Support extension settings and change **Jcl: Analysis-mode** to **BASIC**.

For comprehensive syntactic and semantic linting, we recommend the use of [JCLCheck™ Workload Automation](https://techdocs.broadcom.com/jclcheck) and the [JCL Check extension for VS Code](https://marketplace.visualstudio.com/items?itemName=broadcomMFD.jcl-check-support).

### Outline View and Breadcrumbs

The extension enables outline view and the breadcrumbs navigation bar at the top of the edit window, which show the structure of elements within the program and allow easy navigation between them.

### Hover and Navigation

Hover over symbols, procedure calls and overrides to inspect their values or target statements.

Use **Go to Definition** and **Find All References** to navigate symbols, in-stream and cataloged procedures, procedure steps, DD and OUTPUT overrides, and INCLUDE members.

### Code Snippets

Before you write your JCL code from scratch, search the snippet library for useful templates.

1. Press **F1** to open the command palette and run the command **Snippets: Insert Snippet**.
2. Choose the type of snippet you want to insert.
3. Fill in the templated values to complete the JCL statement.

You can also type the name of a snippet in the editor and use the VS Code autocomplete feature to add the snippet.

## Language Server Settings

The following settings can be customized in the JCL Language Support extension settings.

### Customize System Symbols

To specify custom system symbols which create new or override the built-in symbols, edit the `jcl.systemSymbols` parameter in `settings.json`. Add symbols as JSON elements with the format `{ "SYSNAME": "SYS1" }`. 

To report a missing symbol as a hint instead of an error, set the value of the symbol to `null`. To do this for every symbol, set the whole setting to `null`.

### Specify EBCDIC Code Page

Specify the EBCDIC code page that your JCL source uses in the setting **Jcl: Pseudo Charset**. The default value is IBM1047. Characters such as national characters are interpreted according to this code page.

## Dependency Support

If you have the Zowe Explorer extension installed with a profile configured, the LSP features of JCL Language Support are extended to INCLUDE members and procedure libraries. To enable dependency support, specify a profile name in **Jcl: Zowe Profile** in the JCL Language Support extension settings. This profile can be any profile type that Zowe Explorer supports. If **Jcl: Zowe Profile** is not specified, the default `zosmf` profile in your team configuration file is used.

INCLUDE members and cataloged procedures are automatically searched for in the libraries of the JCLLIB statement. If your procedure libraries are not referenced directly in the job, specify them in **Jcl: Proclist** in the JCL Language Support extension settings.

When you change a loaded member in Zowe Explorer, open documents that use it are analyzed again. To reload members from your libraries and analyze all open JCL documents again, press **F1** to open the command palette and run the command **JCL: Clear Cache and Reanalyze All Open JCL Documents**.

## Hyperlinks

If you have the Zowe Explorer extension installed with a profile configured, data set names and USS paths in the code display as hyperlinks. This feature is enabled for data sets in `DSN=` parameters, USS paths in `PATH=` parameters, and library names in `JCLLIB` statements. **CTRL+click** the hyperlink to open the data set or USS file in Zowe Explorer.

Hyperlinks open PDS members, sequential data sets, and USS files. If you click on a hyperlink of a PDS library with no member specified, the library opens in the Zowe Explorer Data Sets view. Other data set types, such as VSAM, are still underlined as links but cannot be opened. Wildcarded values are not linked.

If a data set name or USS path contains a variable that is defined in the code, the data set or USS file can still be opened with a hyperlink.

If you open your JCL code in Zowe Explorer, the same profile that is used to open the data set is used to open hyperlinks. To enable hyperlinks for files that are opened any other way, specify a profile name in **Jcl: Zowe Profile** in the JCL Language Support extension settings. This profile can be any profile type that Zowe Explorer supports. If **Jcl: Zowe Profile** is not specified, the default `zosmf` profile in your team configuration file is used.
