## Escenario construido con Kraken

**my_first.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de un Tag

@user3 @web
Scenario: Como usuario creo un tag y lo asigno a una publicacion
  Given I navigate to page "http://localhost:2368/ghost/#/signin"
  And I am logged
  And I wait for 5 seconds
  And I navigate to tags section
  And I wait for 5 seconds
  And I select public tags section
  And I click to create a tag
  And I fill just name field for public tag
  When I click to save
  And I wait for 2 seconds
  And I navigate to post section
  And I select a post
  And I click to open post settings
  And I add a tag to post
  Then I go back to posts section
  And I wait for 2 seconds
  And I navigate to tags section
```
***
**step.js**
```javascript
const { Given, When, Then } = require('@cucumber/cucumber'); 

Given('I am logged', async function() {
    let identificationElement = await this.driver.$('#identification');
    await identificationElement.setValue("br.garciam1@uniandes.edu.co");

    let passwordElement = await this.driver.$('#password');
    await passwordElement.setValue("0123456789");
 
    let element = await this.driver.$('#ember5');
    return await element.click();
})
Given('I navigate to tags section', async function() {
    let membersElement = await this.driver.$("a[href='#/tags/']");
    return await membersElement.click();
})
Given('I click to create a tag', async function() {
    let newTagElement = await this.driver.$('a[href="#/tags/new/"]');
    return await newTagElement.click();
})
Given('I fill just name field for public tag', async function() {
    let newTagElement = await this.driver.$('input#tag-name');
    return await newTagElement.setValue(this.newTagName);
})
When('I navigate to post section', async function() {
    let membersElement = await this.driver.$("a[href='#/posts/']");
    return await membersElement.click();
})
When('I select a post', async function() {
    let membersElement = await this.driver.$(".gh-posts-list-item");
    return await membersElement.click();
})
When('I click to open post settings', async function() {
    let postSettingsElement = await this.driver.$(".gh-btn-action-icon svg");
    return await postSettingsElement.click();
})
When('I add a tag to post', async function() {
    let postSettingsElement = await this.driver.$("#tag-input");
    await postSettingsElement.click();

    let tagsFirstElement = await this.driver.$('li[data-option-index="0"]');
    await tagsFirstElement.click();

    let updateBtnElement = await this.driver.$('button[data-test-button="publish-save"]');
    await updateBtnElement.click();
})
Then('I go back to posts section', async function() {
    let membersElement = await this.driver.$("a[href='#/posts/']");
    return await membersElement.click();
})


When('I select public tags section', async function() {
    let saveElement = await this.driver.$('button[data-test-tags-nav="public"]');
    return await saveElement.click();
})
Then('I click the first tag', async function() {
    let tagElement = await this.driver.$('.gh-list h3');
    await tagElement.click();
})
When('I edit a public tag', async function() {
    let newTagElement = await this.driver.$('input#tag-name');
    await newTagElement.setValue("#" + this.newTagName);

    let colorElement = await this.driver.$('input[name="accent-color"]');
    await colorElement.setValue("0000FF");

    let slugElement = await this.driver.$('input[data-test-input="tag-slug"]');
    await slugElement.setValue("#" + this.newTagName);

    let textAreaElement = await this.driver.$('textarea.gh-tag-details-textarea');
    await textAreaElement.setValue(this.newTagDescription);
})
When('I click to save', async function() {
    let saveElement = await this.driver.$('section button[data-test-button="save"]');
    return await saveElement.click();
})
When('I select {string} tags section', async function(tagSetting) {
    let saveElement = await this.driver.$('button[data-test-tags-nav="' + tagSetting + '"]');
    return await saveElement.click();
})
When('I edit an internal tag', async function() {
    let newTagElement = await this.driver.$('input#tag-name');
    await newTagElement.setValue(this.newTagName);

    let colorElement = await this.driver.$('input[name="accent-color"]');
    await colorElement.setValue("0000FF");

    let slugElement = await this.driver.$('input[data-test-input="tag-slug"]');
    await slugElement.setValue(this.newTagName);

    let textAreaElement = await this.driver.$('textarea.gh-tag-details-textarea');
    await textAreaElement.setValue(this.newTagDescription);
})
Given('I navigate to internal tags section', async function() {
    let membersElement = await this.driver.$("a[href='#/tags/?type=internal']");
    return await membersElement.click();
})
```

## Escenario construido con Cypress

**ghost.feature**

***
**ghost.js**

```javascript

```