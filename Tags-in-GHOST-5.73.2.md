## Escenario construido con Kraken

**tag.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de un Tag

@user1 @web
Scenario: Como usuario creo un nuevo tag publico e interno
  Given I navigate to page "http://localhost:2368/ghost/#/signin"
  And I am logged
  And I wait for 5 seconds
  And I navigate to tags section
  And I click to create a tag
  And I fill just name field for public tag
  When I click to save
  And I navigate to tags section
  And I wait for 2 seconds
  And I click to create a tag
  And I fill just name field for internal tag
  When I click to save
  Then I navigate to tags section
  And I wait for 2 seconds
  And I click the first tag

```
***
**tag.js**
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
When('I click to save', async function() {
    let saveElement = await this.driver.$('section button[data-test-button="save"]');
    return await saveElement.click();
})
Given('I fill just name field for internal tag', async function() {
    let newTagElement = await this.driver.$('input#tag-name');
    return await newTagElement.setValue("#" + this.newTagName);
})
Then('I click the first tag', async function() {
    let tagElement = await this.driver.$('.gh-list h3');
    await tagElement.click();
})
```