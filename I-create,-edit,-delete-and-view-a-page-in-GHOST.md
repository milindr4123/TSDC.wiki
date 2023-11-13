## Escenario construido con Kraken

**my_first.feature**
```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de una Página - Page

@user1 @web
Scenario: As a user, I create, edit, delete and view a page.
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
  When  I enter new title "Edit title - Page Ghost"
  And   I wait for 3 seconds
  When  I click in Preview button again
  And   I wait for 5 seconds
  When  I click in Editor button again
  And   I wait for 3 seconds
  When  I click in the Page settings button
  And   I wait for 1 seconds
  When  I click in the Delete page button
  And   I wait for 2 seconds
  When  I click in the Delete button
  And   I wait for 1 seconds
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

When('I click in Preview button', async function () {
    let element  = await this.driver.$('section button[data-test-button="publish-preview"]');
    await element.click();
});

When('I click in Editor button', async function () {
    let element  = await this.driver.$('button.gh-btn-editor');
    await element.click();
});

When('I enter new title {string}', async function (title) {
    let element = await this.driver.$('textarea.gh-editor-title');
    return await element.setValue(title);
});

When('I click in Preview button again', async function () {
    let element  = await this.driver.$('section button[data-test-button="publish-preview"]');
    await element.click();
});

When('I click in Editor button again', async function () {
    let element  = await this.driver.$('button.gh-btn-editor');
    await element.click();
});

When('I click in the Page settings button', async function () {
    let element  = await this.driver.$('button.settings-menu-toggle');
    await element.click();
});

When('I click in the Delete page button', async function () {
    let element  = await this.driver.$('button.gh-btn-outline');
    await element.click();
});

When('I click in the Delete button', async function () {
    let element  = await this.driver.$('button.gh-btn-red');
    await element.click();
});

```

## Escenario construido con Cypress

**ghost.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de una Página - Page

    Scenario: As a user, I create, edit, delete and view a page.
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
        When  I enter new title
        When  I click in Preview button again
        When  I click in Editor button again
        When  I click in the Page settings button
        When  I click in the Delete page button
        When  I click in the Delete button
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

When("I enter new title", () => {
  cy.get("textarea.gh-editor-title").type("Edit title - Page Ghost");
  cy.wait(1000);
});

When("I click in Preview button again", () => {
  cy.get('button[data-test-button="publish-preview"]').click();
  cy.wait(5000);
});

When("I click in Editor button again", () => {
  cy.get('.left').find('button.gh-editor-back-button').click()
  cy.wait(5000);
});

When("I click in the Page settings button", () => {
  cy.get("button.settings-menu-toggle").click();
  cy.wait(3000);
});

When("I click in the Delete page button", () => {
  cy.get("button.gh-btn-outline").click();
  cy.wait(3000);
});

When("I click in the Delete button", () => {
  cy.get("button.gh-btn-red").click();
  cy.wait(3000);
});	
```
