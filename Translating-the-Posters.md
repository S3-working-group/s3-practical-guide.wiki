## Proposed Workflow

We upload the current spreadsheet with translations in XSLX-Format into the new posters project on crowdin and set it up so that all languages are properly recognized. <https://support.crowdin.com/csv-xlsx-configuration/#multilingual-spreadsheets>

In the long run, it's probably a good idea to create one XLSX file per poster, so that we can provide context to the translators via uploading images of the posters and mapping the texts <https://support.crowdin.com/translation-process-overview/#upload-screenshots> (that would be a tremendous hassle in one large file).

When working on the posters, changes would be tracked either in a changelog, or directly in the google sheets that contain the source strings.

Proposed Source File Format for one Poster:

| String  | Context |
| ------------- | ------------- |
| BG_4 Dimensions_EN | Filename of the poster  |
| Four Dimensions  | Title of the Poster  |
| ... | ... |

Crowdin supports the following bilingual file formats:

* XLSX: supports multilingual spreadsheets (one column per each language), see <https://support.crowdin.com/csv-xlsx-configuration/#multilingual-spreadsheets>
* CSV
* XLIFF (contains translation status for each string, untranslated strings are marked with state="needs-translation" attribute)
*  QT TS

## Check which strings are already translated

To find out for which strings the translations have been updated, just set a filter in the editor:

![filter](https://user-images.githubusercontent.com/520442/54640570-67479000-4a90-11e9-8d2a-3db05ccbe1f0.png)

## Onboarding Translators

Place any important onboarding information for translators in the public description field in Project Settings

The information placed in this field appears on the main page of a project, so every translator will notice this info

![Public-Description](https://user-images.githubusercontent.com/520442/54640833-feace300-4a90-11e9-9fae-f865b384a1c5.png)

![description](https://user-images.githubusercontent.com/520442/54641006-65320100-4a91-11e9-9287-33e780afdf3c.png)
