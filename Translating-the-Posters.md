## Proposed Workflow

We upload the current spreadsheet with translations in XSLX-Format into the new posters project on crowdin and set it up so that all languages are properly recognized. So we would have get all existing translations in Crowdin <https://support.crowdin.com/csv-xlsx-configuration/#multilingual-spreadsheets>

Then we would create one Google Sheet file per poster, so that it becomes simple to provide context to the translators via uploading images of the posters and mapping the texts <https://support.crowdin.com/translation-process-overview/#upload-screenshots> (that would be a tremendous hassle in one large file). We would download those files as XLSX and import them to Crowdin (see idea for automating this below).

Proposed Source File Format for one Poster (trivial):

| String  | Context |
| ------------- | ------------- |
| BG_4 Dimensions_EN | Filename of the poster  |
| Four Dimensions  | Title of the Poster  |
| ... | ... |



1. **Tracking changes** When working on the posters, changes would be tracked either in a changelog, or directly in the google sheets that contain the source strings.
2. **Upload to crowdin** We could automate uploading the google sheets to crowdin (wget the document `/export?format=xlsx`, upload via [crowdin CLI](https://support.crowdin.com/cli-tool/)) as a new branch). 
3. (optional) **Attach strings to screenshots of the posters**
4. **Translation** Translators are notified when new untranslated strings are available. They translate them. 
6. **Proofreading** When the project is fully translated, proofreaders are notified, and they proofread. We might even add a second proofreading step (so that each lead translator for the practical guide could then proofread their language as well)
7. **Updating Grafio files** When proofreading for a language is complete, proofreaders would notify the people who update the files. They then review all translations that have been added (or updated) after they last updated the file directly in Crowdin, and update the Grafio files (see below **Identify updated translations**) 
8. **Export** Grafio files are exported to PDF. 
9. **Celebrate**

That is a pretty simple and foolproof workflow, because: any changes in the posters that somehow have not been tracked would be identified when mapping strings to images of the posters.



## Background Info

### Bilingual File Formats in Crowdin

Crowdin supports the following bilingual file formats:

* XLSX: supports multilingual spreadsheets (one column per each language), see <https://support.crowdin.com/csv-xlsx-configuration/#multilingual-spreadsheets>
* CSV
* XLIFF (contains translation status for each string, untranslated strings are marked with state="needs-translation" attribute)
*  QT TS

### Identify updated translations

To find out for which strings the translations have been updated, just set a filter in the editor:

![filter](https://user-images.githubusercontent.com/520442/54640570-67479000-4a90-11e9-8d2a-3db05ccbe1f0.png)

### Onboarding Translators

Place any important onboarding information for translators in the public description field in Project Settings

The information placed in this field appears on the main page of a project, so every translator will notice this info

![Public-Description](https://user-images.githubusercontent.com/520442/54640833-feace300-4a90-11e9-9fae-f865b384a1c5.png)

![description](https://user-images.githubusercontent.com/520442/54641006-65320100-4a91-11e9-9287-33e780afdf3c.png)