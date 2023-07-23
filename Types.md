# Types
## Ability Score Improvement
Elements of the type Ability Score Improvement represent the ability score improvement option.<br/>
For example the Strength [ASI](#ability-score-improvement):
````xml
<element name="Ability Score Increase (Strength)" type="Ability Score Improvement" source="Player’s Handbook" id="ID_PHB_FEAT_ASI_STRENGTH">
    <compendium display="false" />
    <supports>...</supports>
    <description>
        ...
    </description>
    <setters>
        ...
    </setters>
    <rules>
        ...
    </rules>
</element>
````
### Optional Child Elements
Elements of type *Ability Score Improvement* can have the following nested elements:

| name                                         | XML Tag                       | required |
|----------------------------------------------|-------------------------------|----------|
| [supports](child-elements.md#supports)       | `<supports></supports>`       | YES      |
| [compendium](child-elements.md#compendium)   | `<compendium></compendium>`   | NO       |
| [description](child-elements.md#description) | `<description></description>` | NO       |
| [setters](child-elements.md#setters)         | `<setters></setters>`         | YES      |
| [rules](child-elements.md#rules)             | `<rules></rules>`             | NO       |

### Required Rules and Setters Elements
<!-- tabs:start -->

#### **Rules**
Rules _required_ for this Element to function.

<!-- tabs:start -->

###### **stat**
**Attributes**<br>

| key   | value                                           |
|-------|-------------------------------------------------|
| name  | _any valid ability_                             |
| value | _amount by which to increase the ability score_ |
| alt   | Ability Score Increase                          |

**Content**<br>
None

**Example**<br>
````xml
<rules>
    <stat name="constitution" value="1" alt="Ability Score Increase" />
</rules>
````

<!-- tabs:end -->

#### **Setters**

Setters _required_ for this Element to function.

<!-- tabs:start -->

###### **allow duplicate**
**Attributes**

| key   | value                                           |
|-------|-------------------------------------------------|
| name  | allow duplicate                                 |

**Content**<br>
Boolean `(true, false)`<br>
_Defaults to false if setter not provided_

**Example**<br>
````xml
<setters>
    <set name="allow duplicate">true</set>
</setters>
````

<!-- tabs:end -->

<!-- tabs:end -->

## Archetype
## Archetype Feature
## Armor
## Background Feature
## Background Variant
## Class
Elements of the type Class represent character classes.<br/>
For example the Wizard [Class](#class):
````xml
<element name="Wizard" type="Class" source="Player’s Handbook" id="ID_WOTC_PHB_CLASS_WIZARD">
    <description>
        ...
    </description>
    <sheet display="false">
        ...
    </sheet>
    <setters>
        ...
    </setters>
    <rules>
        ...
    </rules>
    <multiclass id="ID_WOTC_PHB_MULTICLASS_WIZARD">
        ...
    </multiclass>
</element>
````
### Child Elements
Elements of type *Class* can have the following nested elements:

| name                                         | XML Tag                       | required |
|----------------------------------------------|-------------------------------|----------|
| [description](child-elements.md#description) | `<description></description>` | NO       |
| [sheet](child-elements.md#sheet)             | `<sheet></sheet>`             | NO       |
| [setters](child-elements.md#setters)         | `<setters></setters>`         | YES      |
| [rules](child-elements.md#rules)             | `<rules></rules>`             | NO       |
| [multiclass](child-elements.md#multiclass)   | `<multiclass></multiclass>`   | NO       |

### Required Rules and Setters Elements
<!-- tabs:start -->

#### **Setters**
Setters _required_ for this Element to function.

<!-- tabs:start -->

###### **hd**
**Attributes**

| key  | value |
|------|-------|
| name | hd    |

**Content**<br>
Any valid hit die.

**Example**<br>
````xml
<setters>
    <set name="hd">d8</set>
</setters>
````
<!-- tabs:end -->
<!-- tabs:end -->

## Class Feature
## Companion
## Companion Action
## Companion Feature
## Companion Reaction
## Companion Trait
## Dragonmark
## Feat
## Feat Feature
## Grants
## Information
## Internal
## Item
## Language
## Magic Item
## Magic School
## Option
## Proficiency
## Race
## Race Variant
## Racial Trait
## Rule
## Source
## Spell
## Sub Race
## Support
## Vision
## Weapon
## Weapon Category
## Weapon Property