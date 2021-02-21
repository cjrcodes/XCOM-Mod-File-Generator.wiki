## Functions

<dl>
<dt><a href="#showCheckboxes">showCheckboxes(docId)</a></dt>
<dd><p>Expands/collapses checkbox dropdowns</p>
</dd>
<dt><a href="#resetArrays">resetArrays()</a></dt>
<dd><p>Reset all arrays that store all form results when generateFiles method is called</p>
</dd>
<dt><a href="#selectAllCheckboxes">selectAllCheckboxes(buttonId, docId)</a></dt>
<dd><p>Select/deselect all checkboxes for a given section (e.g. part types, armor templates section)</p>
</dd>
<dt><a href="#defaultPTsCheck">defaultPTsCheck()</a></dt>
<dd><p>Enable default part types, special group made to select head, torso, arms, legs.
Corresponds to the &quot;Standard&quot; quick select part type checkbox.</p>
</dd>
<dt><a href="#selectCheckboxes">selectCheckboxes(parentId, docId)</a></dt>
<dd><p>Select/deselect checkboxes, made for quick select checkboxes to check their grouped checkboxes</p>
</dd>
<dt><a href="#reportFormValues">reportFormValues()</a></dt>
<dd><p>Reports form values to populate arrays and values to be used in the generateFiles method and final result</p>
</dd>
<dt><a href="#hasArmorTemplate">hasArmorTemplate(part)</a></dt>
<dd><p>Determines if a part has an armor template. Generally, only major clothing items have armor templates (i.e. torso, arms, legs)</p>
</dd>
<dt><a href="#getArmorAbbreviation">getArmorAbbreviation(armorTemplate)</a></dt>
<dd><p>Get armor abbreviation of an enabled armor template.
(e.g. &quot;kevlarArmor&quot; returns &quot;KV&quot;)</p>
</dd>
<dt><a href="#getArmorCharacterTemplate">getArmorCharacterTemplate(armorTemplate)</a></dt>
<dd><p>Get armor character template of an enabled armor template.
(e.g. &quot;kevlarArmor&quot; returns &quot;Soldier&quot;)</p>
</dd>
<dt><a href="#generateFiles">generateFiles()</a></dt>
<dd><p>Generates files for the end user</p>
</dd>
</dl>

<a name="showCheckboxes"></a>

## showCheckboxes(docId)
Expands/collapses checkbox dropdowns

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| docId | <code>string</code> | Document id of selected dropdown |

<a name="resetArrays"></a>

## resetArrays()
Reset all arrays that store all form results when generateFiles method is called

**Kind**: global function
<a name="selectAllCheckboxes"></a>

## selectAllCheckboxes(buttonId, docId)
Select/deselect all checkboxes for a given section (e.g. part types, armor templates section)

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| buttonId | <code>string</code> | String passed as 'selectall' or 'deselectall' to determine which action to take |
| docId | <code>document.getElementById</code> | Document element section to select/deselect checkboxes |

<a name="defaultPTsCheck"></a>

## defaultPTsCheck()
Corresponds to the "Standard" quick select part type checkbox.torso, arms, legs.

**Kind**: global function
<a name="selectCheckboxes"></a>

## selectCheckboxes(parentId, docId)
Select/deselect checkboxes, made for quick select checkboxes to check their grouped checkboxes

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| parentId | <code>document.getElementById</code> | Document id of the quick select checkbox selected |
| docId | <code>document.getElementById</code> | Document id of the checkboxes to be checked |

<a name="reportFormValues"></a>

## reportFormValues()
Reports form values to populate arrays and values to be used in the generateFiles method and final result

**Kind**: global function
<a name="hasArmorTemplate"></a>

## hasArmorTemplate(part)
Determines if a part has an armor template. Generally, only major clothing items have armor templates (i.e. torso, arms, legs)

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| part | <code>string</code> | Part to be checked |

<a name="getArmorAbbreviation"></a>

## getArmorAbbreviation(armorTemplate)
Get armor abbreviation of an enabled armor template.
(e.g. "kevlarArmor" returns "KV")

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| armorTemplate | <code>string</code> | Armor selected |

<a name="getArmorCharacterTemplate"></a>

## getArmorCharacterTemplate(armorTemplate)
Get armor character template of an enabled armor template.
(e.g. "kevlarArmor" returns "Soldier")

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| armorTemplate | <code>string</code> | Armor selected |

<a name="generateFiles"></a>

## generateFiles()
Generates files for the end user

**Kind**: global function