# Templates

![new template](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/manage_template_01.png)

Templates define the structure of a CSV file for the processing step. You can define and manage which columns are inspected and cleaned.

To create a new template, drag and drop one of the CSV files over the dropdown list. This will read the first few lines of the file and create the columns in the template. You may also add the columns manually using the "Add a column" link. Note that if your CSV has column headings in the first row, ensure the following feature is enabled:

![file has column headers](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/manage_template_02.png)

In the column listing, columns that require de-identification should have the **sensitive** switch enabled:

![define column inspection](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/manage_template_03.png)

If no further configuration is needed, give the template a name and click the **Save** link to create the template.

![save the template](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/manage_template_04.png)

## Advanced settings

These features can be toggled on or off per template. Text pattern recognition, reference file lookups, or a mix of both are used to determine characteristics. In some cases, false positives will be identified depending on the text being processed. These features can be disabled as required.

|feature|description|
|-------|-----------|
|Add tracking identifier|This appends a random number to the replacement text. If the text being replaced occurs more than once, the same tracking value is added, allowing the identification of repearting text values|
|A person's age|Ïdentifies text such as "2 yrs old"|
|UK bank account and card numbers|This may collide with hospital PAS numbers or other identifiers co-incide with UK bank and credit card formats|
|UK currency values|Identifies text such as "2p", "20 pence"|
|Long and short dates|Identifies various common date formats such as "20th Aug 2020"|
|Email and @mention text||
|Ethnicity / nationality|This may be a source of false positives e.g. "American car wash"|
|Street and place names|Based on [Ordnance Survey's OpenNames](https://www.ordnancesurvey.co.uk/business-government/products/open-map-names) dataset|
|Street and place names (pattern matched)||
|Names|Person first names and surnames. These have been sourced from various online data sets|
|Names (pattern)||
|National roads|UK motorway and national A roads|
|NHS numbers|10 digit medical record identifier|
|UK postcode|Based on [standard text patterns](https://ideal-postcodes.co.uk/guides/uk-postcode-format)|
|Remove potential false positives|Disable previously identified false positives in past projects that used PSCleaner (not recommended)|
|Remove potential false positives (pattern)||
|Time of day|Identifies text such as "8am"|
|UK telephone numbers||
|URLs||

## What happens if all of the above features are enabled?

Note: the text below is fictional and any resemblance to real persons or events is co-incidental.

**Before**

![before de-identification](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/manage_template_05.png)

**After**

![after de-identification](https://github.com/NELCSU/PSCleaner/blob/master/docs/images/manage_template_06.png)
