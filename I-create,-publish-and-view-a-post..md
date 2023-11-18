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
describe('Edit and delete post using Ghost web app', function() {
    it('visits Ghost web app', function() {
        cy.fixture('post').then((post) => {
            cy.wrap(post).each((post) => {
                signIn(post.email, post.password);
                editDeletePost(post.postName, post.postColor, post.postDescription, post.changePostName);
            })
        })
    })
})



function signIn(user, password){
    cy.visit('http://localhost:2368/ghost/#/signin');
    cy.wait(1000);
    cy.get('input').then(inputs => {
        var inputText = inputs.get(0);
        var inputPassword = inputs.get(1);
        cy.wrap(inputText).type(user, {force: true});
        cy.wrap(inputPassword).type(password, {force: true});
        
    });
    cy.wait(2000);
    cy.get('button#ember5').click()
    cy.wait(2000);
    cy.url().then((url) => {
        if(url == 'http://localhost:2368/ghost/#/dashboard'){
            cy.url().should('eq', 'http://localhost:2368/ghost/#/dashboard');
            cy.get('.gh-user-avatar').should('exist').and('be.visible')
        }else{
            throw new Error('No ingresó a la aplicación');
        }
    })
}

async function editPost(name, description){
    openPostView();
    openNewPostView();
    cy.get('[placeholder="Post title"]').type(name, {force: true})
    cy.wait(1000);
    cy.get('p[data-koenig-dnd-droppable="true"]').type(description, {force: true})
    cy.wait(1000);
    cy.contains('span','Posts').click();
    cy.wait(1000);
    cy.get('div[class="gh-posts-list-item-group"]').eq(2).click();
    cy.wait(1000);
    cy.get('button[title="Settings"]').click();
    cy.wait(1000);
}

function openPostView(){
    cy.get('[data-test-nav="posts"]').should('exist').and('be.visible')
    cy.get('[data-test-nav="posts"]').click()
}

function openNewPostView(){
    cy.contains('span', 'New post').as('spanConTexto');
    cy.get('@spanConTexto').click();
}

async function editDeletePost(name, description){
    openPostView();
    openNewPostView();
    cy.get('[placeholder="Post title"]').type(name, {force: true})
    cy.wait(1000);
    cy.get('p[data-koenig-dnd-droppable="true"]').type(description, {force: true})
    cy.wait(1000);
    cy.contains('span','Posts').click();
    cy.wait(2000);
    cy.contains('span','Publish').click();    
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

