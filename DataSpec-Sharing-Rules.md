Regular is intended to make defining and sharing data standards much simpler.
Once perfected, it's easy to export DataSpec rules into **JSON** format, which can be shared around the team, the office or with the entire world! 

&nbsp;
# Exporting DataSpec Rules
- To export one or more rules, simply click the **Transfer Rules** button on the Regular ribbon and select **Export Rules**. The following dialog will ask you which rules you want to export to the **.json** format.

<p align="center">
  <img src="https://user-images.githubusercontent.com/29973601/114719934-782a6480-9d2f-11eb-8917-149f51e9b889.jpg" width="514">
</p>

The data is structured like so:

| Field                   | Description  |
| -----------             | ------------ |
| RuleName                | The user-given name of a rule. |
| TargetCategoryObjects   | An array of Revit's user-visible categories, and whether this rule tracks them or not. |
| RegexRuleParts          | An array of Rule-Parts, from which DataSpec data format rules are specified. |
| TrackingParameterObject | Information about the parameter this rule validates data against. |
| ToolTip                 | This information displays when a user's mouse hovers over a rule in the Rule Manager. |
| RegexString             | This is the Regular Expression, created from the user-specified Rule-Parts array. |
| MatchType               | Remembers whether the rule is set to Exact Match, Match Beginning, Match End or Match Anywhere. |
| IsStagingRule           | Used internally by Regular. |
| DateTimeCreated         | The date and time this rule was created. |
| LastModified            | The last time this rule was edited. |
| CreatedBy               | The rule author's name. |
| RuleGuid                | A unique reference code to this rule. |
| ValidationScore         | The validation score last time this rule was executed. | 

&nbsp;
# Importing DataSpec Rules

- To import rules from a **.json** file, simply click the **Transfer Rules** button and select **Import Rules**. The following dialog will appear:

<p align="center">
  <img src="https://user-images.githubusercontent.com/29973601/114721595-faffef00-9d30-11eb-8907-54d87694d2d8.jpg" width="514">
</p>

Select one or more rules to import. 

**NOTE: Regular rules cannot share the same Rule Name. Therefore, if there are naming conflicts when a rule/rules are imported, you will need to resolve this using the next dialog, which appears automatically.**

<p align="center">
  <img src="https://user-images.githubusercontent.com/29973601/114722120-6fd32900-9d31-11eb-8054-02acc455ff32.jpg" width="341">
</p>

* Selecting **Replace** will replace the rule in your document with the same-named rule in the JSON file.
* Selecting **Replace All** will have the same effect for all rules being imported that encounter a naming collision.
* Selecting **Rename** will rename the imported rule, affixing 'copy' to its name. Both old and new rules will be kept.
* Selecting **Rename All** will have the same effect for all rules being imported that encounter a naming collision.
* Selecting **Skip** will cancel the import of this rule.
* Selecting **Skip All** will cancel the import of all rules that encounter a naming collision.