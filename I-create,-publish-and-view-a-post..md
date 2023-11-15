## Escenario construido con Kraken

**my_first.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de un Post- Post

@user3 @web
Scenario: As a user, I create and view a post.
  Given I navigate to post "http://localhost:2368/ghost/#/signin"
  When  I am logged "<USERNAME1>" and "<PASSWORD1>"
  When  I click in Post link 
  When  I click in New Post link "//a[@href='#/editor/post/']"
  When  I click the Post settings button
  When  I enter Post URL "New Post in GHOST"
  When  I click the Post settings button
  When  I click in Post link 
  When  I click in Editor button  
  When  I Edit a Post "Es editado"
  When  I Publish Post
  When  I click in Post link 
```
***
**step.js**
```javascript
const { Given, When, Then } = require('@cucumber/cucumber'); 


Given('I navigate to post {string}', async function (postURL) {
    await this.driver.url(postURL);
});

Given('I am logged {kraken-string} and {kraken-string}', async function(email, password) {
    let identificationElement = await this.driver.$('#identification');
    await identificationElement.setValue(email);

    let passwordElement = await this.driver.$('#password');
    await passwordElement.setValue(password);
 
    let element = await this.driver.$('#ember5');
    return await element.click();
})

When('I click in Post link', async function () {
    let element = await this.driver.$('a[href="#/posts/"]');
    await element.waitForExist({ timeout: 20000 });
    await element.waitForDisplayed({ timeout: 20000 });    
    await element.waitForClickable({ timeout: 20000 });
    await element.click();
});

When('I click in New Post link {kraken-string}', async function (enlace) {
    let element = await this.driver.$(enlace);
    await element.click();
});

When('I click the Post settings button', async function () {
    let element  = await this.driver.$('button.settings-menu-toggle');
    element.click();
});

When('I enter Post URL {kraken-string}', async function (url) {
    let element = await this.driver.$('#url');
    await element.setValue(url);
});


When('I click in Editor button', async function () {
    let element  = await this.driver.$('span.gh-post-list-cta.edit');
    await element.waitForExist({ timeout: 20000 });
    await element.waitForDisplayed({ timeout: 20000 });    
    await element.waitForClickable({ timeout: 20000 });    
    await element.click();
});


//Escenario 2
When('I Edit a Post {kraken-string}', async function (message) {
    let element = await this.driver.$('textarea.gh-editor-title.ember-text-area.gh-input.ember-view');
    await element.click();
    await element.setValue(message);
});

When('I Publish Post', async function () {
    let element = await this.driver.$('button.gh-btn.gh-btn-editor.darkgrey.gh-publish-trigger');
    await element.waitForExist({ timeout: 20000 });
    await element.waitForDisplayed({ timeout: 20000 });    
    await element.waitForClickable({ timeout: 20000 }); 
    await element.click();
    let element2 = await this.driver.$('button.gh-btn.gh-btn-black.gh-btn-large');
    await element2.waitForExist({ timeout: 20000 });
    await element2.waitForDisplayed({ timeout: 20000 });    
    await element2.waitForClickable({ timeout: 20000 }); 
    await element2.click();
});

```
***
**properties.json**
```javascript
{
    "USERNAME1": "xdxdd",
    "PASSWORD1": "xdfff"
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

