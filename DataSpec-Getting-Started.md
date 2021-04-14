## Creating A Rule

To get started, click on the DataSpec Rule Manager button in the Regular ribbon tab -> ![RegularIcons_RuleManager](https://user-images.githubusercontent.com/29973601/113906011-af4ac400-97cb-11eb-8356-063e2033d8ca.png)    
All of your DataSpec rules live in the Revit document, and the Rule Manager is where you can view, create, edit or delete any existing rules. In a Revit document with no pre-existing rules, the Rule Manager window will look empty, like so:

![RuleManagerNew](https://user-images.githubusercontent.com/29973601/113907811-b541a480-97cd-11eb-86d7-05ac2a09657b.jpg)

- To create a new rule, click on the **New Rule** button. The Rule Editor window should appear.
- See examples of how rules are built up piece-by-piece in our [Examples section.](https://github.com/OliverEGreen/Regular/wiki/DataSpec-Examples)

Once a rule has been specified, it lives within the Revit document. Even if a user doesn't have Regular installed, the rule information will still be in the document (they just won't be able to access it!). Once you've created a rule, it will appear in the Rule Manager like so:

![RuleManagerWithRule](https://user-images.githubusercontent.com/29973601/113907288-10bf6280-97cd-11eb-89f0-6310eb679400.JPG)

## Managing Rules
- Once defined, rules are saved into the Revit model, and can be easily accessed and edited at any time. To edit a rule, open the Rule Manager dialog and click the blue pencil icon next to a rule.
- To delete a rule, simply click the red 'x' button next to that rule.
- To duplicate a rule, as a convenient basis for creating a new rule, select a rule and click on the 'Duplicate Rule' button. The editor window will then appear. 
- Rules can be exported to or imported from .JSON files using the 'Transfer Rules' button.

## Validating Data

- Once a rule has been defined, users can select the rule by clicking on it and pressing the **Execute** button. 
- Executing a rule will expand a resizable side panel and begin creating a validation report. The UI will be frozen as this report is created. Executing our example rule displays the following report:

![RuleManagerValidityReport](https://user-images.githubusercontent.com/29973601/113907502-58de8500-97cd-11eb-9627-983b897aa299.JPG)

- Once the report has run, DataSpec will report what percentage of data was valid against your chosen rule.
- Data can be sorted by clicking any of the column headers.
- Where data has been found to be invalid against the rule, a randomised value has been generated in compliance with the rule's format standards.
- For ease of use, any of the target parameter values can be edited and revalidated directly in the UI, by clicking and re-typing a new value in the cell.
- Validation reports can be easily exported to .CSV format for review in other software.

## Rule Parts
DataSpec rules are defined using a series of 'rule parts', which are arranged in a specific sequence by the user. Let's examine each of these rule parts in detail:

**Any Alphanumeric (A-Z, 0-9)** will allow any letter or number in a code. Case specificity can be toggled between only uppercase, lowercase or any case by clicking on the A-Z button in the rule part body.  
>This equates to the regex `'[A-Z0-9]'`, `'[a-z0-9]'` or `'[A-Za-z0-9]'`, depending on the chosen case options.

**Any Letter (A-Z)** refers to any single letter in a code. Case specificity can be toggled between only uppercase, lowercase or any case by clicking on the A-Z button in the rule part body.  
>This equates to the regex `'[A-Z]'`, `'[a-z]'` or `'[A-Za-z]'`, depending on the chosen case options.

**Any Digit (0-9)** allows for any single digit in a value.  
>This equates to the regex `'\d'`

**Custom Text** allows the user to specify any particular word or symbol they want. This is defined by clicking the 'Edit' button and typing in the text box once the rule part has been added.  
>This can be useful for company names, such as 'ACME'.
>Protected regex symbols are automatically sanitised from any user input.
>This can be made case sensitive by ticking the 'Case Sensitive' checkbox.

**Option Set** lets the user define several options for part of a code, any of which will be accepted by the validator.  
>As with Custom Text, any protected regex symbols are sanitised as they are entered.
>These options can be made case sensitive by ticking the 'Case Sensitive' checkbox.

**Full Stop (.)** is a simple shortcut for defining a `'.'` character.

**Hyphen (-)** is a simple shortcut for defining a `'-'` character.

**Underscore (_)** is a simple shortcut for defining a `'_'` character.

**Open Parenthesis '('** and **Close Parenthesis ')'** are simple shortcuts for defining the `'('` and `')'` characters.

*Please Note: Any rule part can be made optional by ticking the 'Optional' checkbox in the rule part body.*