## Escenario construido con Kraken

**tag.feature**

```javascript
Feature: CRUD of Tags
  
@user1 @web
Scenario: Como usuario edito un tag publico e interno
  Given I navigate to page "http://localhost:3001/ghost/#/signin"
  And I am logged with version 3
  And I wait for 5 seconds
  And I navigate to tags section
  And I wait for 5 seconds
  When I select public tags section
  And I click the first tag
  And I edit a public tag
  And I click to save
  And I wait for 1 seconds
  And I navigate to tags section
  And I select internal tags section
  And I click the first tag
  And I edit an internal tag
  And I click to save
  Then I navigate to internal tags section
  And I click the first tag
```
***
**tag.js**

```javascript
const { Given, When, Then } = require('@cucumber/cucumber');
const fs = require('fs');
const path = require('path');

Given('I am logged with version 3', async function () {
    let identificationElement = await this.driver.$('input[name="identification"]');
    await identificationElement.setValue(this.email);

    let passwordElement = await this.driver.$('input[name="password"]');
    await passwordElement.setValue(this.oldPassword);

    let element = await this.driver.$('button[type="submit"]');
    return await element.click();
})
Given('I navigate to tags section', async function () {
    let membersElement = await this.driver.$("a[href='#/tags/']");
    return await membersElement.click();
})
Given('I navigate to internal tags section', async function () {
    let membersElement = await this.driver.$("a[href='#/tags/?type=internal']");
    return await membersElement.click();
})
Given('I click to create a tag', async function () {
    let newTagElement = await this.driver.$('a[href="#/tags/new/"]');
    return await newTagElement.click();
})
Given('I fill just name field for public tag', async function () {
    let newTagElement = await this.driver.$('input#tag-name');
    return await newTagElement.setValue(this.newTagName);
})
Given('I fill just name field for internal tag', async function () {
    let newTagElement = await this.driver.$('input#tag-name');
    return await newTagElement.setValue("#" + this.newTagName);
})
Then('I click the first tag', async function () {
    let tagElement = await this.driver.$('.gh-list h3');
    await tagElement.click();
})
When('I click to save', async function () {
    let saveElement = await this.driver.$('header section button');
    return await saveElement.click();
})
When('I select public tags section', async function() {
    let publicTagsElement = await this.driver.$$('section.view-actions button.gh-btn')[0];
    return await publicTagsElement.click();
})
When('I edit a public tag', async function() {
    let newTagElement = await this.driver.$('input#tag-name');
    await newTagElement.setValue("#" + this.newTagName);

    let colorElement = await this.driver.$('input[name="accent-color"]');
    await colorElement.setValue("0000FF");

    let slugElement = await this.driver.$('input[name="slug"]');
    await slugElement.setValue("#" + this.newTagName);

    let textAreaElement = await this.driver.$('textarea.gh-tag-details-textarea');
    await textAreaElement.setValue(this.newTagDescription);
})
When('I select internal tags section', async function() {
    let internalSectionElement = await this.driver.$$('section.view-actions button.gh-btn')[1];
    return await internalSectionElement.click();
})
When('I edit an internal tag', async function() {
    let newTagElement = await this.driver.$('input#tag-name');
    await newTagElement.setValue(this.newTagName);

    let colorElement = await this.driver.$('input[name="accent-color"]');
    await colorElement.setValue("0000FF");

    let slugElement = await this.driver.$('input[name="slug"]');
    await slugElement.setValue("#" + this.newTagName);

    let textAreaElement = await this.driver.$('textarea.gh-tag-details-textarea');
    await textAreaElement.setValue(this.newTagDescription);
})
```