# Linking Azure DevOps Builds

Each DOrc project knows where to find the artefacts it deploys. That
"where" is three pieces of information you set on the project:

1. **Azure DevOps URL** — the organisation / collection URL, e.g.
   `https://dev.azure.com/YourOrg`.
2. **Azure DevOps Project(s)** — one or more Azure DevOps project names
   to scan for build pipelines. Separate multiple values with `;`.
3. **Build Definition Regex** — a regular expression that matches the
   names of the build pipelines whose builds DOrc should let you
   deploy.

When you open `/deploy` and pick a DOrc project, the API queries Azure
DevOps for every pipeline in those projects, filters them through your
regex, and offers their builds in the *Build* combo box. Build names
appear in the format

```
<Azure DevOps Project>;<Pipeline Name>
```

## Where to set it

Open the **Projects** page (`/projects`) in the DOrc website. The grid
has columns for *Name*, *Azure DevOps Url*, *Azure DevOps Project(s)*
and *Build Definition Regex*. Click your project to edit it (you need
**Write** on the project, or the **Admin** role; new projects can be
created by **PowerUsers**).

![image](https://github.com/user-attachments/assets/8bc13c3e-7e96-4582-9dcc-2037ce2de3b9)

## Writing the regex

The regex is matched against pipeline names. Combine multiple pipelines
with `|`, anchor with `^` to match the start of the name, and escape any
literal regex metacharacters.

A regex matching three pipelines:

```
^MyService\.main$|^MyService\.release/.*|^Shared\.Lib\.main$
```

Tips:

- Add `^…$` anchors when you want exact matches, otherwise a substring
  match is enough.
- Test in `/deploy` immediately after saving — if the *Build* combo box
  is empty, the regex isn't matching anything.
- Pipeline names *do* change. If a renamed pipeline disappears from the
  picker, update the regex.

## Updating the regex via API

If you'd rather not click through the UI, the same fields are exposed
on the REST API. The fields you'll set are `ArtefactsUrl`,
`ArtefactsSubPaths` (the Azure DevOps project list) and
`ArtefactsBuildRegex`. Full instructions and an example payload are in
[REST API Reference](REST-API-Reference).

## Common situations

- **The combo on `/deploy` is empty.** Either the build hasn't run yet,
  or the regex doesn't match the pipeline name. Double-check both.
- **The wrong builds appear.** Tighten the regex with `^` / `$` and an
  exact pipeline name.
- **Builds from one project missing.** Check *Azure DevOps Project(s)*
  contains the project name (DOrc only scans projects listed there).
