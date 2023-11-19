## Escenario construido con Kraken

**my_first.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de un Post- Post

@user1 @web
Scenario: As a user, I create and view a post.
  Given I navigate to post "http://localhost:2368/ghost/#/signin"
  And  I am logged
  And I wait for 4 seconds
  And  I navigate to post section
  And  I click in New Post link
  And  I click the Post settings button
  And I wait for 4 seconds
  And  I click the Post settings button  
  And  I navigate to post section
  And  I click in New Post link
  And I wait for 4 seconds
  When I Fill Post
  And  I navigate to post section
  And I wait for 4 seconds
  Then I select a post 
```
***
**step.js**
```javascript
const { Given, When, Then } = require('@cucumber/cucumber'); 

Given('I navigate to post {string}', async function (postURL) {
    await this.driver.url(postURL);
});

Given('I am logged', async function() {
    let identificationElement = await this.driver.$('#identification');
    await identificationElement.setValue(this.email);

    let passwordElement = await this.driver.$('#password');
    await passwordElement.setValue(this.oldPassword);
 
    let element = await this.driver.$('#ember5');
    return await element.click();
})

When('I navigate to post section', async function() {
    let membersElement = await this.driver.$("a[href='#/posts/']");
    return await membersElement.click();
})

Given('I click in New Post link', async function () {
    let editor_post = await this.driver.$('a[href="#/editor/post/"]');
    waitForElement(editor_post)
    await editor_post.click();
});

Given('I click the Post settings button', async function () {
    let element  = await this.driver.$('button.settings-menu-toggle');
    waitForElement(element)
    await element.click();
});

When('I Fill Post', async function () {
    let element  = await this.driver.$('textarea.gh-editor-title.ember-text-area.gh-input.ember-view');
    waitForElement(element)
    await element.setValue("Prueba");
    await element.click();
});


When('I select a post', async function() {
    let membersElement = await this.driver.$(".gh-posts-list-item");
    return await membersElement.click();
})

async function waitForElement(element) {
    await element.waitForExist({ timeout: 20000 });
    await element.waitForDisplayed({ timeout: 20000 });    
    await element.waitForClickable({ timeout: 20000 }); 
}
```
***
**post.js**

```javascript
[
    {
        "name": "Represent a superadmin user",
        "email": "sebasmiranda1393@gmail.com",
        "password": "Comercio2020*",
        "postName": "TestNewPost",
        "postColor": "0000FF",
        "postDescription": "Este es un post de prueba",
        "changePostName": "Nombre diferente"
    }
]

```

## Escenario construido con Cypress

**post.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de una Publicación - Post
     
    Scenario: As a user, I create and view a post.
        Given I navigate to Ghost
        When  I Enter Address Email
        And   I Enter Password
        And   I Click in Sign In
        Then  I should be redirected to Dashboard
        When  I click in Posts
        Then  I should be redirected to the Posts
        When  I Click the "New post" Button
        Then  I should be redirected to the new post
        When  I Enter Title "New Post in GHOST"
        And   I click the Settings Button
        Then  The Settings Menu should be opened
        When  I click again on the Settings Button
        And   I Click in Preview Button
        And   I Click in Editor Button
        Then  I should be redirected to the Post
        When  I Click in Posts link again
        Then  I should be redirected to the Posts
```
***
**post.js**

```javascript
import { Given, When, Then, And } from "cypress-cucumber-preprocessor/steps"

Cypress.on('uncaught:exception', (err, runnable) => {
  if (err.message.includes('TransitionAborted') || err.message.includes('TaskCancelation')) {
      return false;
  }
  
  return true;
});

let portVersion;
let datetime = new Date().toISOString().replace(/:/g,".");

Given('I navigate to Ghost', () => {
  cy.fixture('ports').then((port) => {
    portVersion = port.v1
    cy.visit(`http://localhost:${port.v1}/ghost//#/signin`);
  });
  cy.screenshot(datetime + '-PostGhostV5/SignInGhost');
});

When("I Enter Address Email", () => {
  cy.fixture('credentials').then((credentials) => {
    cy.get("#identification").type(credentials.email, {force: true})
  });
  cy.screenshot(datetime + '-PostGhostV5/EnterYourEmail');
  cy.wait(1000);
});

When("I Enter Password", () => {
  cy.fixture('credentials').then((credentials) => {
    cy.get("#password").type(credentials.password, {force: true})
  });
  cy.screenshot(datetime + '-PostGhostV5/EnterYourPassword');
  cy.wait(1000);
});

When("I Click in Sign In", () => {
  cy.get("#ember5").click();
  cy.screenshot(datetime + '-PostGhostV5/ClickSignInButton');
  cy.wait(1000);
});

Then("I should be redirected to Dashboard", () => {
  cy.url().should("eq", `http://localhost:${portVersion}/ghost/#/dashboard`);
  cy.screenshot(datetime + '-PostGhostV5/DashboardPage');
  cy.wait(1000);
});

When("I click in Posts", () => {
  cy.get("a[href='#/posts/'][data-test-nav='posts']").click();
  cy.screenshot(datetime + '-PostGhostV5/PostsLink');
  cy.wait(1000);
});

Then("I should be redirected to the Posts", () => {
  cy.url().should("eq", `http://localhost:${portVersion}/ghost/#/posts`);
  cy.screenshot(datetime + '-PostGhostV5/PostsPage');
  cy.wait(1000);
});

When('I Click the {string} Button', (linkText) => {
  cy.get('section.view-actions').contains(linkText).click();
  cy.screenshot(datetime + '-PostGhostV5/NewPostsButton');
  cy.wait(1000);
});

Then("I should be redirected to the new post", () => {
  cy.url().should("eq", `http://localhost:${portVersion}/ghost/#/editor/post`);
  cy.screenshot(datetime + '-PostGhostV5/NewPostRedirect');
  cy.wait(1000);
});

When("I Enter Title {string}", (title) => {
  cy.get("textarea.gh-editor-title").type(title);
  cy.screenshot(datetime + '-PostGhostV5/EnterTitlePost');
  cy.wait(1000);
});

When("I click the Settings Button", () => {
  cy.get("button.settings-menu-toggle").click();
  cy.screenshot(datetime + '-PostGhostV5/SettingsButton');
  cy.wait(1000);
});

Then('The Settings Menu should be opened', () => {
  cy.get('div.settings-menu-container').should('be.visible');
  cy.screenshot(datetime + '-PostGhostV5/SettingsMenuVisible');
  cy.wait(1000);
});

When("I click again on the Settings Button", () => {
  cy.get("button.settings-menu-toggle").click();
  cy.screenshot(datetime + '-PostGhostV5/SettingsMenuAgain');
  cy.wait(1000);
});

When("I Click in Preview Button", () => {
  cy.get('button[data-test-button="publish-preview"]').click();
  cy.screenshot(datetime + '-PostGhostV5/PreviewButton');
  cy.wait(1000);
});

When("I Click in Editor Button", () => {
  cy.get('.left').find('button.gh-editor-back-button').click()
  cy.screenshot(datetime + '-PostGhostV5/EditorButton');
  cy.wait(1000);
});

Then("I should be redirected to the Post", () => {
  cy.url().should("include", `http://localhost:${portVersion}/ghost/#/editor/post`);
  cy.screenshot(datetime + '-PostGhostV5/PostsPage');
  cy.wait(1000);
});

When("I Click in Posts link again", () => {
  cy.get("a[href='#/posts/'].gh-editor-back-button").click();
  cy.screenshot(datetime + '-PostGhostV5/PostLinkAgain');
  cy.wait(1000);
});

When("I Enter Edit Title {string}", (title) => {
  cy.get("textarea.gh-editor-title").type(title);
  cy.screenshot(datetime + '-PostGhostV5/EnterTitlePage');
  cy.wait(1000);
});

When("I Click in Publish Button", () => {
  cy.get('section button[data-test-button="publish-flow"]').click();
  cy.screenshot(datetime + '-PostGhostV5/PublishButton');
  cy.wait(1000);
});

When("I Click in Continue, final review button", () => {
  cy.get('button[data-test-button="continue"]').click()
  cy.screenshot(datetime + '-PostGhostV5/ContinuePublish');
  cy.wait(1000);
});

When("I Click in Publish Post, right now button", () => {
  cy.get('button[data-test-button="confirm-publish"]').click();
  cy.screenshot(datetime + '-PostGhostV5/ConfirmPublish');
  cy.wait(1000);
});

When("I click in Published Post", () => {
  cy.get('div.gh-post-bookmark-content').click();
  cy.screenshot(datetime + '-PostGhostV5/PostPublished');
  cy.wait(1000);
});

Then("I should be redirected to the Published Post", () => {
  cy.url().should("include", `http://localhost:${portVersion}/ghost/#/editor/post`);
  cy.screenshot(datetime + '-PostGhostV5/NewPostRedirected');
  cy.wait(1000);
});

When("I click in the Delete Post", () => {
  cy.get("button.gh-btn-outline").click();
  cy.screenshot(datetime + '-PostGhostV5/DeletePostButton');
  cy.wait(1000);
});

When("I Click in the Delete Button", () => {
  cy.get("button.gh-btn-red").click();
  cy.screenshot(datetime + '-PostGhostV5/DeleteButton');
  cy.wait(1000);
});

Then("I should be redirected", () => {
  cy.url().should("eq", `http://localhost:${portVersion}/ghost/#/posts`);
  cy.screenshot(datetime + '-PostGhostV5/Posts');
  cy.wait(1000);
});

When("I Click in Back to Editor Link", () => {
  cy.get('button[data-test-button="back-to-editor"]').click();
  cy.screenshot(datetime + '-PostGhostV5/BackToEditor');
  cy.wait(1000);
});

When("I Click in Unpublish Button", () => {
  cy.get('section button[data-test-button="update-flow"]').click();
  cy.screenshot(datetime + '-PostGhostV5/UnpublishButton');
  cy.wait(1000);
});

When("I Click in Unpublish and revert to private draft Button", () => {
  cy.get('button[data-test-button="revert-to-draft"]').click();
  cy.screenshot(datetime + '-PostGhostV5/Unpublish');
  cy.wait(1000);
});
```
