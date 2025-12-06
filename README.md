# mailmerge

Google Drive mail merger. Pulls rows from google spreadsheet into separate pages of a doc based on a template.
Based on https://console.cloud.google.com/apis/api/sheets.googleapis.com/credentials?project=mailmerge-406807&supportedpurview=project

# Usage

Create a google service with required permissions and download the oauth credentials.json.
* https://developers.google.com/apps-script/samples/automations/mail-merge

Create template doc with variables denoted as {{varname}}, these will reference column names.
If {{varname}} with whitespace before it is the only thing on the line, the line will be removed if varname is unset for a specific row e.g. address line 2 if not entered will not create whitespace.
Use spaces for indentation, none of the formatting tools google drive has.

In mailmerge.py, set the doc and sheets id based on the URLs.

Run mailmerge.py.

# Contact

Use claude to help debug.
