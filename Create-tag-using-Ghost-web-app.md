## Escenario construido con Kraken

**my_first.feature**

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

## Escenario construido con Cypress

**ghost.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de una Página - Page

    Scenario: As a user, I create and view a page.
        Given I navigate to page Ghost
        When  I enter email
        When  I enter password
        When  I click in Sign in button
        When  I click in Pages link
        Then  Validate the Pages link
        When  I click in New Page link
        Then  Validate the New Page link
        When  I click the Page settings button
        When  I enter Page URL "New Page in GHOST"
        When  I click again on the page settings button
        When  I click again in Pages link
        When  I click in Preview button
        When  I click in Editor button
        When  I click in Pages link again
```
***
**ghost.js**

```javascript
import { Given, When, Then, And } from "@badeball/cypress-cucumber-preprocessor";

Given('I navigate to page Ghost', () => {
  cy.visit("http://localhost:2368/ghost/#/signin");
  
});

When("I enter email", () => {
  cy.get("#identification").type("j.corredore@uniandes.edu.co");
  cy.wait(1000);
});

When("I enter password", () => {
  cy.get("#password").type("01234567890");
  cy.wait(1000);
});

When("I click in Sign in button", () => {
  cy.get("#ember5").click();
  cy.wait(2000);
});

When("I click in Pages link", () => {
  cy.get("a[href='#/pages/']").click();
  cy.wait(3000);
});

Then("Validate the Pages link", () => {
  cy.url().should("eq", "http://localhost:2368/ghost/#/pages");
  cy.wait(3000);
});

When("I click in New Page link", () => {
  cy.get("a[href='#/editor/page/']").click();
  cy.wait(3000);
});

Then("Validate the New Page link", () => {
  cy.url().should("eq", "http://localhost:2368/ghost/#/editor/page");
  cy.wait(3000);
});

When("I click the Page settings button", () => {
  cy.get("button.settings-menu-toggle").click();
  cy.wait(2000);
});

When('I enter Page URL "New Page in GHOST"', () => {
  cy.get("#url").type("New Page in GHOST");
  cy.wait(2000);
})

When("I click again on the page settings button", () => {
  cy.get("button.settings-menu-toggle").click();
  cy.wait(1000);
});

When("I click again in Pages link", () => {
  cy.get("a[href='#/pages/']").click();
  cy.wait(5000);
});

When("I click in Preview button", () => {
  cy.get('button[data-test-button="publish-preview"]').click();
  cy.wait(5000);
});

When("I click in Editor button", () => {
  cy.get('.left').find('button.gh-editor-back-button').click()
  cy.wait(5000);
});

When("I click in Pages link again", () => {
  cy.get("a[href='#/pages/']").click();
  cy.wait(3000);
});	
```