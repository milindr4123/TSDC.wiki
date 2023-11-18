## Escenario construido con Kraken

**my_first.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de un Post- Post

@user5 @web
Scenario: As a user, I create, publish, unpublish and view a post.
  Given I navigate to post "http://localhost:2368/ghost/#/signin"
    When  I am logged
  And  I wait for 4 seconds
  And  I navigate to post section
  And  I wait for 2 seconds
  And  I click in New Post link
  And I Fill Post
  And  I click the Post settings button
  And  I enter Post URL "New Post in GHOST"
  And  I click the Post settings button
  And  I navigate to post section
  When I select a post
  And  I wait for 2 seconds
  And  I Publish Post
  And  I wait for 2 seconds
  Then   I navigate to post section
  And  I wait for 2 seconds
  And I check posts published
  And  I wait for 2 seconds
  And  I select a post
  And  I wait for 2 seconds
  Then I Unpublish Post
  And  I wait for 2 seconds
  And  I navigate to post section
  And  I wait for 2 seconds
  And  I select a post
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

When('I Publish Post', async function () {
    let element = await this.driver.$('button.gh-btn.gh-btn-editor.darkgrey.gh-publish-trigger');
    waitForElement(element)
    await element.click();
    let element2 = await this.driver.$('button.gh-btn.gh-btn-black.gh-btn-large');
    waitForElement(element2)
    await element2.click();
    let element3 = await this.driver.$('button[data-test-button="confirm-publish"]');
    waitForElement(element3)    
    await element3.click();
});

Then('I check posts published', async function() {
    let element1 = await this.driver.$('a[title="Published"]');
    await element1.click();
})

When('I Unpublish Post', async function () {
    let element = await this.driver.$('button[class="gh-btn gh-btn-editor darkgrey gh-unpublish-trigger"]');
    waitForElement(element)    
    await element.click();
    let element1 = await this.driver.$('button[class="gh-revert-to-draft"]');
    waitForElement(element1)    
    await element1.click();
});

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

