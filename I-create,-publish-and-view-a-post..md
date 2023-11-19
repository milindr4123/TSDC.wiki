## Escenario construido con Kraken

**my_first.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de un Post- Post

@user3 @web
Scenario: As a user,  Create Post, edit Post, assig tag to a menber y view Post.
  Given I navigate to post "http://localhost:2368/ghost/#/signin"
  And  I am logged
  And  I wait for 4 seconds
  And  I navigate to tags section
  And  I click to create a tag
  And  I fill just name field for public tag
  When I click to save
  And  I wait for 2 seconds
  And I navigate to tags section
  And  I wait for 2 seconds
  And  I navigate to post section 
  And  I wait for 2 seconds
  And  I click in New Post link
  And  I click the Post settings button
  And  I wait for 2 seconds
  And  I assign tag to post
  And  I wait for 2 seconds
  And  I enter Post URL "New Post in GHOST"
  And  I wait for 2 seconds
  And  I click the Post settings button
  And  I navigate to post section  
  And  I navigate to post section
  And  I select a post
  When I Fill Post
  And  I wait for 2 seconds
  And  I navigate to post section
  And  I wait for 2 seconds
  And  I select a post
  And  I Edit a Post "es editado"
  And  I wait for 2 seconds
  And  I click in Post link 
  And  I wait for 2 seconds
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

Given('I navigate to tags section', async function() {
    let membersElement = await this.driver.$("a[href='#/tags/']");
    return await membersElement.click();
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

When('I select a post', async function() {
    let membersElement = await this.driver.$(".gh-posts-list-item");
    return await membersElement.click();
})

When('I Fill Post', async function () {
    let element  = await this.driver.$('textarea.gh-editor-title.ember-text-area.gh-input.ember-view');
    waitForElement(element)
    await element.setValue("Prueba");
    await element.click();
});

When('I Edit a Post {kraken-string}', async function (message) {
    let element = await this.driver.$('textarea.gh-editor-title.ember-text-area.gh-input.ember-view');
    waitForElement(element)
    await element.click();
    await element.setValue(message);
});


Given('I click in Post link', async function () {
    let element = await this.driver.$('a[href="#/posts/"]');
    waitForElement(element)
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
## Escenario construido con Cypress

**post.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de una Publicación - Post
     
    Scenario: As a user, I create and publish a post.
        Given I navigate to Ghost
        When  I Enter Address Email
        And   I Enter Password
        And   I Click in Sign In
        Then  I should be redirected to Dashboard
        When  I click in Posts
        Then  I should be redirected to the Posts
        When  I Click the "New post" Button
        Then  I should be redirected to the new post
        When  I Enter Title "New Post in GHOST 3"
        And   I click the Settings Button
        Then  The Settings Menu should be opened
        When  I click again on the Settings Button
        And   I Click in Preview Button
        And   I Click in Editor Button
        And   I Click in Publish Button
        And   I Click in Continue, final review button
        And   I Click in Publish Post, right now button
        Then  I should be redirected to the Published Post
```
***
**post.js**

```javascript
Given('I navigate to Ghost', () => {
  cy.visit("http://localhost:2368/ghost/#/signin");
  cy.screenshot('SignInGhost');
});

When("I Enter Address Email", () => {
  cy.get("#identification").type("j.corredore@uniandes.edu.co");
  cy.screenshot('EnterYourEmail');
  cy.wait(1000);
});

When("I Enter Password", () => {
  cy.get("#password").type("01234567890");
  cy.screenshot('EnterYourPassword');
  cy.wait(1000);
});

When("I Click in Sign In", () => {
  cy.get("#ember5").click();
  cy.screenshot('ClickSignInButton');
  cy.wait(2000);
});

Then("I should be redirected to Dashboard", () => {
  cy.url().should("eq", "http://localhost:2368/ghost/#/dashboard");
  cy.screenshot('DashboardPage');
  cy.wait(5000);
});

When("I click in Posts", () => {
  cy.get("a[href='#/posts/'][data-test-nav='posts']").click();
  cy.screenshot('PostsLink');
  cy.wait(3000);
});

Then("I should be redirected to the Posts", () => {
  cy.url().should("eq", "http://localhost:2368/ghost/#/posts");
  cy.screenshot('PostsPage');
  cy.wait(5000);
});

When('I Click the {string} Button', (linkText) => {
  cy.get('section.view-actions').contains(linkText).click();
  cy.screenshot('NewPostsButton');
  cy.wait(5000);
});

Then("I should be redirected to the new post", () => {
  cy.url().should("eq", "http://localhost:2368/ghost/#/editor/post");
  cy.screenshot('NewPostRedirect');
  cy.wait(2000);
});

When("I Enter Title {string}", (title) => {
  cy.get("textarea.gh-editor-title").type(title);
  cy.screenshot('EnterTitlePost');
  cy.wait(1000);
});

When("I click the Settings Button", () => {
  cy.get("button.settings-menu-toggle").click();
  cy.screenshot('SettingsButton');
  cy.wait(2000);
});

Then('The Settings Menu should be opened', () => {
  cy.get('div.settings-menu-container').should('be.visible');
  cy.screenshot('SettingsMenuVisible');
  cy.wait(2000);
});

When("I click again on the Settings Button", () => {
  cy.get("button.settings-menu-toggle").click();
  cy.screenshot('SettingsMenuAgain');
  cy.wait(1000);
});

When("I Click in Preview Button", () => {
  cy.get('button[data-test-button="publish-preview"]').click();
  cy.screenshot('PreviewButton');
  cy.wait(5000);
});

When("I Click in Editor Button", () => {
  cy.get('.left').find('button.gh-editor-back-button').click()
  cy.screenshot('EditorButton');
  cy.wait(5000);
});

Then("I should be redirected to the Post", () => {
  cy.url().should("include", "http://localhost:2368/ghost/#/editor/post");
  cy.screenshot('PostsPage');
  cy.wait(5000);
});

When("I Click in Posts link again", () => {
  cy.get("a[href='#/posts/'].gh-editor-back-button").click();
  cy.screenshot('PostLinkAgain');
  cy.wait(2000);
});

When("I Enter Edit Title {string}", (title) => {
  cy.get("textarea.gh-editor-title").type(title);
  cy.screenshot('EnterTitlePage');
  cy.wait(1000);
});

When("I Click in Publish Button", () => {
  cy.get('section button[data-test-button="publish-flow"]').click();
  cy.screenshot('PublishButton');
  cy.wait(5000);
});

When("I Click in Continue, final review button", () => {
  cy.get('button[data-test-button="continue"]').click()
  cy.screenshot('ContinuePublish');
  cy.wait(2000);
});

When("I Click in Publish Post, right now button", () => {
  cy.get('button[data-test-button="confirm-publish"]').click();
  cy.screenshot('ConfirmPublish');
  cy.wait(3000);
});

When("I click in Published Post", () => {
  cy.get('div.gh-post-bookmark-content').click();
  cy.screenshot('PostPublished');
  cy.wait(3000);
});

Then("I should be redirected to the Published Post", () => {
  cy.url().should("include", "http://localhost:2368/ghost/#/editor/post/");
  cy.screenshot('NewPostRedirected');
  cy.wait(2000);
});

Then("I should be redirected", () => {
  cy.url().should("eq", "http://localhost:2368/ghost/#/posts");
  cy.screenshot('Posts');
  cy.wait(2000);
});

When("I Click in Back to Editor Link", () => {
  cy.get('button[data-test-button="back-to-editor"]').click();
  cy.screenshot('BackToEditor');
  cy.wait(3000);
});

When("I Click in Unpublish Button", () => {
  cy.get('section button[data-test-button="update-flow"]').click();
  cy.screenshot('UnpublishButton');
  cy.wait(3000);
});

When("I Click in Unpublish and revert to private draft Button", () => {
  cy.get('button[data-test-button="revert-to-draft"]').click();
  cy.screenshot('Unpublish');
  cy.wait(3000);
});
```

