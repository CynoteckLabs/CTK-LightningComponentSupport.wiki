# Table of Contents

1. [Pre-Requisites](#pre-requisites)

2. [Adding Component to a New Lightning App](#adding-component-to-a-new-lightning-app)

3. [Adding Component to Existing Lightning App](#adding-component-to-existing-lightning-app)

4. [Set Component Attributes](#set-component-attributes)

    * [Example Configurations](#example-configurations)

    * [Attributes](#attributes)

    * [Sample Use Cases](#sample-use-cases)

    * [Advanced Usage](#advanced-usage)

5. [Considerations](#considerations)

# Usage Guide

## Pre-Requisites

1. Create a fieldset on desired object
2. Add required fields in fieldset

## Adding Component to a New Lightning App

- Switch to Lightning Experience if User is in classic.
- From Setup, search for Lightning app builder, please see below image:-
!["Lightning App Builder"](https://github.com/CynoteckLabs/CTK-LightningComponentSupport/blob/main/CTKDynamicRelatedList/screenshot%20LightningAppBuilder.png)

- Click on **Lightning App Builder**, a popup will appear. Please select option **Record Page** as shown in below image:

- Click **Next** button, a new popup screen will appear, and you will be asked to fill:
  - _Label_: This will be label of lightning page created for e.g. Account Page
  - _Object_: Search and select desired Object from lookup. If User want to add our component to Account record, then select Account.
- Click **Next** button
- Select Appropriate layout for the Page or User can clone the default layout, click **Finish** button. (You should now be in new Record Page just created within App Builder)
- Now, search for **dynamicRelatedList** within right hand side component list and drag this component to desired place within the Page
- Now click on our Component then you will see some attributes in right side of the Page in App builder (please refer below image). Please refer below [**Set Component Attributes**](#set-component-attributes) section for filling them with appropriate values.
- Click **Save** button to save page
- Click **Activate** button to activate page as needed

# Adding Component to Existing Lightning App

Component can be used with any standard or custom object using Lightning App Builder.

- Create a fieldset on related object for which records are to be displayed
- Simply open a record page for primary object in lightning app builder, add the component and set the component attributes

# Set Component Attributes

## Example Configurations

- Create a fieldset on Contact with api name **ActiveContacts**
- Open Account&#39;s page within Lightning app builder
- Set following attributes on component
  - Title = Contacts
  - Header Icon = standard:contact (for more icons refer [https://www.lightningdesignsystem.com/icons/](https://www.lightningdesignsystem.com/icons/))
  - Object = Contact
  - Fieldset Name = ActiveContacts
  - Filters = accountid=&#39;[id]&#39; and Status\_\_c = &#39;ACTIVE&#39;

## Attributes

| **Name** | **Mandatory** | **Type** | **Usage** | **Example** |
| --- | --- | --- | --- | --- |
| Title | Yes | String | Display title of the related list | Contacts |
| Header Icon | No | String | Icon | standard:contact |
| Footer | No | String | Display text in footer | List of active contacts |
| Object Name | Yes | String | API name of object for which records are to be displayed | Contact |
| Fieldset Name | Yes | String | API Name of Object&#39;s fieldset to display columns in related list | Org\_Contacts |
| Action Field Name | No | String | API Name of field to be displayed as link to the record view | Name |
| Filters | Yes | String | Filters in SOQL format to filter records  **Note:** The any field of current record can be used as merge field for criteria (as shown ID field being merged) | accountid="[id]" OR account.ParentId="[id]" |
| Sort by | No | String | API Name of field to sort records | Email |
| Sort Descending | No | Boolean | Set checked, if data to be sorted in descending order. Default value is false |
 |
| Maximum number of records to display | No | Integer | Maximum number of records to display (Default value is 5) | 10 |

##

##

## Sample Use Cases

**Situation:** Your org has 2 level account structure (Organization, Office Location) and you want users to see all opportunities linked to the current account and its organization or office locations.

**Solution:** Use DynamicRelatedList component to display records of Opportunity and set Filter condition as

accountId ="[id]" or accountId ="[parentid]" or account.parentid="[id]" or account.parentid="[parentid]"

**Situation:** Your org has a custom object **Transaction** (API Name: Transaction\_\_c) which has a text field storing ID of multiple objects (like a polymorphic key). Field&#39;s api name is ParentId. You can users to see all transactions related to the account they are viewing

**Solution:** Use DynamicRelatedList component to display records of **Transaction\_\_c** object (Important: Provide api name) and set Filter condition as

parentId ="[id]"

**Situation:** Your users want to see only open opportunities as related list within an account view

**Solution:** Use DynamicRelatedList component to display records of **Opportunity** object and set Filter condition as

accountId ="[id]" and isclosed = false

![Render Component](https://github.com/CynoteckLabs/CTK-LightningComponentSupport/blob/main/CTKDynamicRelatedList/screenshot%20visual.png)

##

## Advanced Usage

1. **Multi-Language Support:** We have 2 messages that are displayed on Component when ***No Data exists to display*** or ***Entered fieldset name is not correct or doesn't exists***. Below are the labels that we have created: -
    * No Data Found
    * No Fieldset Found
    
    For Editing these test messages, go to ***Setup> Custom Labels***. Edit any of the above-mentioned label and update ***Value*** field to desired text.

1. **Display Parent Record Field:** For displaying Parent record field in Component, follow below steps:
    * Create new formula field in Child Object
    * Add new field to fieldset that will be used

# Considerations

- As lightning-datatable is currently not supported in mobile view, this component will also have similar behavior
- Queries should be optimized to ensure better performance for data retrieval