![XCOM Mod File Generator Logo](https://github.com/cjrcodes/XCOM-Mod-File-Generator/blob/master/images/xcomheaderimg.jpg)

## What is the XCOM Mod File Generator?
XCOM Mod File Generator is a configuration file generator for mods for the popular PC game, XCOM 2. Currently, it generates XComContent.ini and XComGame.int files, primarily for squadmates and clothing/gear mods. This helps modders write and configure these files significantly faster.

## Description for those unfamiliar with XCOM or mods
Imagine your favorite video game character, say Super Mario, or even your favorite fictional character. Also imagine you love to play the game XCOM, so much so that you would like your favorite character to appear in XCOM. So you learn how to mod ("mod" is short for modification or modify, in this case, modify game files) XCOM so you can get your character in. You need configuration files for your mod so the game knows that your character's clothing and body parts should appear in-game and what you can do with those parts in-game. With this generator, you specify what parts you'd like (e.g. If your favorite character is Mario, select the Head part type if you want to only import his head), specify the other details from the rest of your modding, take the files generated, and include them in your project in the proper folders. Done! There is more to it, but this project simplifies writing configuration files by orders of magnitude and saves you a lot of time. I know because I've used it with my own mods (@cjrcodes).

## How it works
Configuration files can be thought of being made up of strings (in the computer science/programming sense), so this project utilizes that in the process of writing files. **_XComContent_** files only contain a file header and body part template configs 

### Here is an example of a body part template config:

+BodyPartTemplateConfig=(PartType="Head", DLCName="ChrisSquadmate",TemplateName="MATE_Head_M", ArchetypeName="UPK.Archetypes.ARC_Head_M", Gender=eGender_Male, bCanUseOnCivilian=false, bVeteran=false, Race=eRace_Caucasian)

All those details get filled in as strings from the form input provided by the user. In some cases, values are directly extracted from the form (think connecting HTML and JavaScript, document.getElementById()), stored into a variable, and put into the template string.

### How many config lines get generated?

Generally, it starts with how many genders get selected (as all genders selected get a copy of all selected parts and selected armors). Max, 2 genders are selected. That is genders selected times the number of part types selected times the number of armor templates (if armor templates are selected, along with valid part types).

## Functions (found in main.js, the main file for the project)

<dl>
<dt><a href="#resetArrays">resetArrays()</a></dt>
<dd><p>Reset all arrays that store all form results when generateFiles method is called</p>
</dd>
<dt><a href="#showCheckboxes">showCheckboxes(docId)</a></dt>
<dd><p>Expands/collapses checkbox dropdowns</p>
</dd>
<dt><a href="#selectCheckboxes">selectCheckboxes(parentId, docId)</a></dt>
<dd><p>Select/deselect checkboxes, made for quick select checkboxes to check their grouped checkboxes</p>
</dd>
<dt><a href="#selectAllCheckboxes">selectAllCheckboxes(buttonId, docId)</a></dt>
<dd><p>Select/deselect all checkboxes for a given section (e.g. part types, armor templates section)</p> 
</dd>
<dt><a href="#defaultPTsCheck">defaultPTsCheck()</a></dt>
<dd><p>Enable default part types, special group made to select head, torso, arms, legs.
Corresponds to the &quot;Standard&quot; quick select part type checkbox.</p>
</dd>
<dt><a href="#setPartTypesSelected">setPartTypesSelected()</a></dt>
<dd><p>Get selected part types, store in partTypesEnabled array</p>
</dd>
<dt><a href="#setArmorTemplatesSelected">setArmorTemplatesSelected()</a></dt>
<dd><p>Get selected armor templates, store in armorsEnabled array</p>
</dd>
<dt><a href="#setGendersSelected">setGendersSelected()</a></dt>
<dd><p>Set selected genders from the form, store in gendersEnabled array</p>
</dd>
<dt><a href="#reportFormValues">reportFormValues()</a></dt>
<dd><p>Reports form values to populate arrays (Part types, armor templates, genders selected arrays: any entry/group with the ability to have more than 1 value selected) to be used in the generateFiles method and final result.
Bundles together part types, armor templates, and genders selected functions.</p>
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
<dt><a href="#getTextAndSpecialProperties">getTextAndSpecialProperties()</a></dt>
<dd><p>Gets all text properties and special properties on the form and stores them in their respective variable.</p>
</dd>
<dt><a href="#printFormValues">printFormValues()</a></dt>
<dd><p>Print all form values in the console. Useful for debugging.</p>
</dd>
<dt><a href="#getGenderTagAndLabel">getGenderTagAndLabel(gender)</a></dt>
<dd><p>Gets the gender tag (i.e. Male tag is &quot;_M&quot;) and label (i.e. Male label is &quot;Male&quot;) on the &quot;eGender&quot; passed
Tag stored in index 0, label stored in index 1</p>
</dd>
<dt><a href="#getArchetypeName">getArchetypeName(arcAppendType, partType, arcNameCustomName, genderTag)</a></dt>
<dd><p>Returns an Archetype Name string depending on the selected append type from the user</p>
</dd>
<dt><a href="#generateFiles">generateFiles()</a></dt>
<dd><p>Generates files for the end user</p>
</dd>
</dl>

<a name="resetArrays"></a>

## resetArrays()
Reset all arrays that store all form results when generateFiles method is called

**Kind**: global function
<a name="showCheckboxes"></a>

## showCheckboxes(docId)
Expands/collapses checkbox dropdowns

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| docId | <code>string</code> | Document id of selected dropdown |

<a name="selectCheckboxes"></a>

## selectCheckboxes(parentId, docId)
Select/deselect checkboxes, made for quick select checkboxes to check their grouped checkboxes

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| parentId | <code>document.getElementById</code> | Document id of the quick select checkbox selected |
| docId | <code>document.getElementById</code> | Document id of the checkboxes to be checked |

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
<a name="setPartTypesSelected"></a>

## setPartTypesSelected()
Get selected part types, store in partTypesEnabled array

**Kind**: global function
<a name="setArmorTemplatesSelected"></a>

## setArmorTemplatesSelected()
Get selected armor templates, store in armorsEnabled array

**Kind**: global function
<a name="setGendersSelected"></a>

## setGendersSelected()
Set selected genders from the form, store in gendersEnabled array

**Kind**: global function
<a name="reportFormValues"></a>

## reportFormValues()
Reports form values to populate arrays (Part types, armor templates, genders selected arrays: any entry/group with the ability to have more than 1 value selected) to be used in tBundles together part types, armor templates, and genders selected functions.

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
(e.g. "kevlarArmor" returns "KV")led armor template.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| armorTemplate | <code>string</code> | Armor selected |

<a name="getArmorCharacterTemplate"></a>

## getArmorCharacterTemplate(armorTemplate)
(e.g. "kevlarArmor" returns "Soldier")bled armor template.

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| armorTemplate | <code>string</code> | Armor selected |

<a name="getTextAndSpecialProperties"></a>

## getTextAndSpecialProperties()
Gets all text properties and special properties on the form and stores them in their respective variable.

**Kind**: global function
<a name="printFormValues"></a>

## printFormValues()
Print all form values in the console. Useful for debugging.

**Kind**: global function
<a name="getGenderTagAndLabel"></a>

## getGenderTagAndLabel(gender)
Tag stored in index 0, label stored in index 1d label (i.e. Male label is "Male") on the "eGender" passed

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| gender | <code>string</code> | Gender to have tag and label returned on |

<a name="getArchetypeName"></a>

## getArchetypeName(arcAppendType, partType, arcNameCustomName, genderTag)
Returns an Archetype Name string depending on the selected append type from the user

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| arcAppendType | <code>string</code> | Setting to determine how to structure the archetype name (i.e. "after" will put the custom name after the part type) |
| partType | <code>string</code> | Part type to be appended to string |
| arcNameCustomName | <code>string</code> | Custom name to be appended to string |
| genderTag | <code>string</code> | Gender tag to be appended to string (e.g. After for "Tint" will put that string after the part, "ARC_TorsoTint_M") |

<a name="generateFiles"></a>

## generateFiles()
Generates files for the end user

**Kind**: global function