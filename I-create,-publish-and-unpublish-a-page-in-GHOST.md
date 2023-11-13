## Escenario construido con Kraken

**my_first.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de una Página - Page

@user1 @web
Scenario: As a user, I create, publish and unpublish a page.
  Given I navigate to page "http://localhost:2368/ghost/#/signin"
  And   I wait for 5 seconds
  When  I enter email "j.corredore@uniandes.edu.co"
  And   I wait for 1 seconds
  When  I enter password "01234567890"
  And   I wait for 1 seconds
  When  I click in Sign in button
  And   I wait for 2 seconds
  When  I click in Pages link "//a[@href='#/pages/']"
  And   I wait for 3 seconds
  When  I click in New Page link "//a[@href='#/editor/page/']"
  And   I wait for 3 seconds  
  When  I enter title "New Page in Ghost - title"
  And   I wait for 3 seconds
  When  I click again in Pages link "//a[@href='#/pages/']"
  And   I wait for 5 seconds
  When  I click in Preview button
  And   I wait for 5 seconds
  When  I click in Editor button
  And   I wait for 3 seconds
  When  I click in Publish button
  And   I wait for 3 seconds
  When  I click in Continue, final review button
  And   I wait for 3 seconds
  When  I click in Publish page, right now button
  And   I wait for 5 seconds
  When  I click in Back to Editor link
  And   I wait for 5 seconds
  When  I click in Unpublish button
  And   I wait for 2 seconds
  When  I click in Unpublish and revert to private draft button
  And   I wait for 3 seconds
  When  I click in Pages link "//a[@href='#/pages/']" again
  And   I wait for 3 seconds
```
***
**step.js**

```javascript
const { Given, When, Then } = require('@cucumber/cucumber'); 

When('I enter email {string}', async function (email) {
    let element = await this.driver.$('#identification');
    return await element.setValue(email);
});

When('I enter password {string}', async function (password) {
    let element = await this.driver.$('#password');
    return await element.setValue(password);
});

When('I click in Sign in button', async function() {
    let element = await this.driver.$('#ember5');
    return await element.click();
})

When('I click in Pages link {string}', async function (enlace) {
    let element = await this.driver.$(enlace);
    return await element.click();
});

When('I click in New Page link {string}', async function (enlace) {
    let element = await this.driver.$(enlace);
    return await element.click();
});

When('I enter title {string}', async function (title) {
    let element = await this.driver.$('textarea.gh-editor-title');
    return await element.setValue(title);
});

When('I click again in Pages link {string}', async function (enlace) {
    let element = await this.driver.$(enlace);
    return await element.click();
});

When('I click the Page settings button', async function () {
    let element  = await this.driver.$('button.settings-menu-toggle');
    await element.click();
});

When('I click in Preview button', async function () {
    let element  = await this.driver.$('section button[data-test-button="publish-preview"]');
    await element.click();
});

When('I click in Editor button', async function () {
    let element  = await this.driver.$('button.gh-btn-editor');
    await element.click();
});

When('I click in Publish button', async function () {
    let element  = await this.driver.$('section button[data-test-button="publish-flow"]');
    await element.click();
});

When('I click in Continue, final review button', async function () {
    let element  = await this.driver.$('button[data-test-button="continue"]');
    await element.click();
});

When('I click in Publish page, right now button', async function () {
    let element  = await this.driver.$('button[data-test-button="confirm-publish"]');
    await element.click();
});

When('I click in Back to Editor link', async function () {
    let element  = await this.driver.$('button[data-test-button="back-to-editor"]');
    await element.click();
});

When('I click in Unpublish button', async function () {
    let element  = await this.driver.$('section button[data-test-button="update-flow"]');
    await element.click();
});

When('I click in Unpublish and revert to private draft button', async function () {
    let element  = await this.driver.$('button[data-test-button="revert-to-draft"]');
    await element.click();
});

When('I click again in Pages link {string} again', async function (enlace) {
    let element = await this.driver.$(enlace);
    return await element.click();
});
```

## Escenario construido con Cypress

**ghost.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de una Página - Page

    Scenario: As a user, I create, publish and unpublish a page.
        Given I navigate to page Ghost
        When  I enter email
        When  I enter password
        When  I click in Sign in button
        When  I click in Pages link
        Then  Validate the Pages link
        When  I click in New Page link
        Then  Validate the New Page link        
        When  I enter title
        When  I click again in Pages link
        When  I click in Preview button
        When  I click in Editor button        
        When  I click in Publish button
        When  I click in Continue, final review button
        When  I click in Publish page, right now button
        When  I click in Back to Editor link
        When  I click in Unpublish button
        When  I click in Unpublish and revert to private draft button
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

When("I enter title", () => {
  cy.get("textarea.gh-editor-title").type("New Page in Ghost - title");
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

When("I click in Publish button", () => {
  cy.get('section button[data-test-button="publish-flow"]').click();
  cy.wait(5000);
});

When("I click in Continue, final review button", () => {
  cy.get('button[data-test-button="continue"]').click()
  cy.wait(5000);
});

When("I click in Publish page, right now button", () => {
  cy.get('button[data-test-button="confirm-publish"]').click();
  cy.wait(3000);
});

When("I click in Back to Editor link", () => {
  cy.get('button[data-test-button="back-to-editor"]').click();
  cy.wait(3000);
});

When("I click in Unpublish button", () => {
  cy.get('section button[data-test-button="update-flow"]').click();
  cy.wait(3000);
});

When("I click in Unpublish and revert to private draft button", () => {
  cy.get('button[data-test-button="revert-to-draft"]').click();
  cy.wait(3000);
});

When("I click in Pages link again", () => {
  cy.get("a[href='#/pages/']").click();
  cy.wait(5000);
});
```
