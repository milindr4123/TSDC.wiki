## Escenario construido con Kraken

**my_first.feature**

```javascript
Feature: Creación, Edición, Publicación, Despublicación y Eliminación de un Tag

@user4 @web
Scenario: Como usuario creo un tag, lo edito y lo elimino
  Given I navigate to page "http://localhost:2368/ghost/#/signin"
  And I am logged
  And I wait for 5 seconds
  And I navigate to tags section
  And I wait for 2 seconds
  And I click to create a tag
  And I fill just name field for public tag
  And I click to save
  And I navigate to tags section
  And I wait for 5 seconds
  And I select public tags section
  And I click the first tag
  And I edit a public tag
  And I click to save
  And I wait for 1 seconds
  And I navigate to tags section
  And I select "internal" tags section
  And I click the first tag
  And I edit an internal tag
  And I click to save
  And I navigate to internal tags section
  And I click the first tag
  When I click to delete the tag
  And I confirm to delete the tag
  Then I navigate to internal tags section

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
When('I select public tags section', async function() {
    let saveElement = await this.driver.$('button[data-test-tags-nav="public"]');
    return await saveElement.click();
})
When('I select {string} tags section', async function(tagSetting) {
    let saveElement = await this.driver.$('button[data-test-tags-nav="' + tagSetting + '"]');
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
When('I click to delete the tag', async function() {
    let deleteBtnElement = await this.driver.$('button[data-test-button="delete-tag"]');
    await deleteBtnElement.click();
})
When('I confirm to delete the tag', async function() {
    let confirmBtnElement = await this.driver.$('button[data-test-button="confirm"]');
    await confirmBtnElement.click();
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
describe('Edit and delete tag using Ghost web app', function() {
    it('visits Ghost web app', function() {
        cy.fixture('tags').then((tags) => {
            cy.wrap(tags).each((tag) => {
                signIn(tag.email, tag.password);
                editDeleteTag(tag.tagName, tag.tagColor, tag.tagDescription, tag.changeTagName);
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
    cy.wait(1000);
    cy.get('button#ember5').click()
    cy.wait(1000);
    cy.url().then((url) => {
        if(url == 'http://localhost:2368/ghost/#/dashboard'){
            cy.url().should('eq', 'http://localhost:2368/ghost/#/dashboard');
            cy.get('.gh-user-avatar').should('exist').and('be.visible')
        }else{
            throw new Error('No ingresó a la aplicación');
        }
    })
}

function signOut(){
    cy.url().then((url) => {
        if(url !== 'http://localhost:2368/ghost/#/signin'){
            cy.get('.gh-user-avatar').click()
            cy.wait(1000)
            cy.get('.user-menu-signout').click()
        }
    })
}

function openPostView(){
    cy.get('[data-test-nav="posts"]').should('exist').and('be.visible')
    cy.get('[data-test-nav="posts"]').click()
}

function openTagsView(){
    cy.get('[data-test-nav="tags"]').should('exist').and('be.visible')
    cy.get('[data-test-nav="tags"]').click()
}

function openNewTagView(){
    cy.contains('span', 'New tag').as('spanConTexto');
    cy.get('@spanConTexto').click();
}

function addTagToPost(tagName){
    openPostView();
    cy.get('.gh-posts-list-item').then(item => {
        cy.wrap(item.get(0)).click();
        
    });
    cy.wait(1000);
    cy.get('[title="Settings"]').click()
    cy.wait(1000)
    cy.get('input[type="search"]').then(item => {
        cy.wrap(item.get(0)).type(tagName, {force: true});
        cy.get('[data-option-index="0"]').click();
        cy.wait(1000);
    });
    cy.get('[title="Settings"]').click()
    cy.wait(1000)
    cy.get('[data-test-button="publish-save"]').click();

    
}

async function createTag(name, color, description){
    openTagsView();
    openNewTagView();
    cy.get('#tag-name').type(name, {force: true})
    cy.wait(1000);
    cy.get('.gh-input[name="accent-color"]').type(color, {force: true})
    cy.wait(1000);
    cy.get('#tag-description').type(description, {force: true})
    cy.wait(1000);
    cy.get('[data-test-button="save"]').click();
    cy.wait(2000);
    await cy.get('.ghost-url-preview').invoke('text').then((paragraphText) => {
        let text = paragraphText.split('/')[2]
        checkTagByName(text);
    });
}

async function editTag(name, color, description, editName){
    openTagsView();
    openNewTagView();
    cy.get('#tag-name').type(name, {force: true})
    cy.wait(1000);
    cy.get('.gh-input[name="accent-color"]').type(color, {force: true})
    cy.wait(1000);
    cy.get('#tag-description').type(description, {force: true})
    cy.wait(1000);
    cy.get('[data-test-button="save"]').click();
    cy.wait(2000);
    await cy.get('.ghost-url-preview').invoke('text').then((paragraphText) => {
        let text = paragraphText.split('/')[2]
        checkTagByNameEdit(text, editName);
    });
}

async function editDeleteTag(name, color, description, editName){
    openTagsView();
    openNewTagView();
    cy.get('#tag-name').type(name, {force: true})
    cy.wait(1000);
    cy.get('.gh-input[name="accent-color"]').type(color, {force: true})
    cy.wait(1000);
    cy.get('#tag-description').type(description, {force: true})
    cy.wait(1000);
    cy.get('[data-test-button="save"]').click();
    cy.wait(2000);
    await cy.get('.ghost-url-preview').invoke('text').then((paragraphText) => {
        let text = paragraphText.split('/')[2]
        checkTagByNameDelete(text, editName);
    });
}

function checkTagByName(nameTag){
    openTagsView();
    cy.get(`[title="${nameTag}"]`).should('exist')
    cy.get(`[title="${nameTag}"]`).click();
}

function checkTagByNameEdit(nameTag, editName){
    openTagsView();
    cy.get(`[title="${nameTag}"]`).should('exist')
    cy.get(`[title="${nameTag}"]`).click();
    cy.get('#tag-name').clear().type(editName, {force: true})
    cy.wait(1000);
    cy.get('[data-test-button="save"]').click();
    cy.wait(2000);
}

function checkTagByNameDelete(nameTag, editName){
    openTagsView();
    cy.get(`[title="${nameTag}"]`).should('exist')
    cy.get(`[title="${nameTag}"]`).click();
    cy.get('#tag-name').type(editName, {force: true})
    cy.wait(1000);
    cy.get('[data-test-button="save"]').click();
    cy.wait(2000);
    deleteTag();
}

function deleteTag(){
    cy.get('[data-test-button="delete-tag"]').click();
    cy.wait(2000);
    cy.get('[data-test-button="confirm"]').click();
    cy.wait(2000);
}

```