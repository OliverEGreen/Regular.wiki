# Exporting Rules
Once created, DataSpec rules can be shared around between teams and projects via the **.json** file format.

To export a rule/rules, select the Export Rule tool from the Transfer Rules button in the Regular ribbon.

A dialog will display a list of all rules saved in the current document. Select which rules you wish to export, and click Save.

# Importing Rules
Exported rules can also be loaded into any  open document. To import a rule/rules, select Import Rules from the Transfer Rules button in the Regular ribbon.

A dialog will appear, letting a user select any rules they want to load. Every rule name in a document needs to be unique, so if Regular detects matching rule names between the document's rules and those in the JSON file, the user is presented with an additional dialogue asking them how to resolve this:

- Replace Rule - overwrite the existing rule with data in the JSON file. 
- Rename Rule - import the file stored in JSON, but appear 'copy' to the name.
- Skip Rule - do not import the saved rule. 

# The RegexRule Schema
An exported rules file can be opened and read in any text editor, such as Notepad or Visual Studio Code.

Below is a breakdown of the rule schema, and what each property represents:


| Property                  | Description                                 |
| ------------------------- |-------------------------------------------- | 
| **Rule Name**             | The viewer-visible name of a DataSpec rule. |
| **TargetCategoryObjects** | Used to store which categories this rule does and does not apply to. |
| **RegexRuleParts**        | An array of Rule Part objects, which stores the type and state of each rule part used to define the rule's data format requirements. |
| **RegexString**           | The regular expression representation of the Rule Parts array. |
| **MatchType**             | Saves whether the rule is an Exact Match, Match Beginning, Match End or Match Anywhere type. |
| **IsStagingRule**         | Used internally by DataSpec. |
| **DateTimeCreated**       | The date and time this rule was first saved. |
| **LastModified**          | When this rule was last-modified. |
| **CreatedBy**             | The name of this rule's author. |
| **RuleGuid**              | The unique ID of this rule. | 
