## Escenario construido con Kraken

**my_first.feature**

```javascript
Feature: Change password
  
@user1 @web
Scenario: Como usuario elimino un tag
  Given I navigate to page "http://localhost:2368/ghost/#/signin"
  And I am logged
  And I wait for 5 seconds
  And I click user settings
  And I click to go to profile
  And I wait for 3 seconds
  When I click to change password
  And I wait for 3 seconds
  And I put my old password
  And I put my new password
  And I confirm my new password
  And I click to accept change the password
  And I click to save and close
  And I wait for 2 seconds
  And I click in done button
  And I wait for 1 seconds
  And I click user settings
  And I click to logout
  And I wait for 2 seconds
  Then I login with new credentials
  And I wait for 5 seconds
  And I click user settings
```
***
**step.js**
```javascript
When('I click user settings', async function() {
    let profileSettingsElement = await this.driver.$('div.gh-user-avatar.relative');
    await profileSettingsElement.click();
})
When('I click to go to profile', async function() {
    let profileSettingsElement = await this.driver.$('a[data-test-nav="user-profile"]');
    await profileSettingsElement.click();
})
When('I click to change password', async function() {
    let changePasswordElement = await this.driver.$('div.p-8.py-0 div.false button.cursor-pointer.bg-grey-100 span');
    await changePasswordElement.click();
})
When('I put my old password', async function() {
    let passwordsElement = await this.driver.$$('div.p-8.py-0 div.false div.relative.flex-col.gap-6 div.relative.order-2 input[type="password"]');
    var oldPasswordElement = passwordsElement[0]
    await oldPasswordElement.setValue(this.oldPassword);
})
When('I put my new password', async function() {
    let passwordsElement = await this.driver.$$('div.p-8.py-0 div.false div.relative.flex-col.gap-6 div.relative.order-2 input[type="password"]');
    var oldPasswordElement = passwordsElement[1]
    await oldPasswordElement.setValue(this.newPassword);
})
When('I confirm my new password', async function() {
    let passwordsElement = await this.driver.$$('div.p-8.py-0 div.false div.relative.flex-col.gap-6 div.relative.order-2 input[type="password"]');
    var oldPasswordElement = passwordsElement[2]
    await oldPasswordElement.setValue(this.newPassword);
})
When('I click to accept change the password', async function() {
    let changePasswordElement = await this.driver.$('div.p-8.py-0 div.false button.cursor-pointer.bg-red span');
    await changePasswordElement.click();
})
When('I click to save and close', async function() {
    let changePasswordElement = await this.driver.$('div.p-8.py-6 div.flex.gap-3 button.cursor-pointer.bg-black span');
    await changePasswordElement.click();
})
When('I click in done button', async function() {
    let doneButtonElement = await this.driver.$('button[data-testid="exit-settings"]');
    await doneButtonElement.click();
})
When('I click to logout', async function() {
    let doneButtonElement = await this.driver.$('a[href="#/signout/"]');
    await doneButtonElement.click();
})
Then('I login with new credentials', async function() {
    let identificationElement = await this.driver.$('#identification');
    await identificationElement.setValue(this.email);

    let passwordElement = await this.driver.$('#password');
    await passwordElement.setValue(this.newPassword);
 
    let element = await this.driver.$('#ember5');
    return await element.click();
})

```

## Escenario construido con Cypress

**ghost.feature**

***
**ghost.js**

```javascript
describe('Update user profile using Ghost web app', function() {
    it('visits Ghost web app', function() {
        cy.fixture('tags').then((tags) => {
            cy.wrap(tags).each((tag) => {
                signIn(tag.email, tag.password);
                openProfile();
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

function openProfile(){
    cy.get('.gh-user-avatar').click()
    cy.wait(1000)
    cy.get('[data-test-nav="user-profile"]').click()
    cy.wait(2000)
    cy.contains('span', 'Change password').as('spanConTexto');
    cy.get('@spanConTexto').click();
    cy.wait(2000)
    cy.get('input.peer[type="password"]').then(inputs => {
        var inputText = inputs.get(0);
        cy.wrap(inputText).type('s3d7zGVjiQp6xF', {force: true});
        cy.wait(1000)
        inputText = inputs.get(1);
        cy.wrap(inputText).type('s3d7zGVjiQp6xF#', {force: true});
        cy.wait(1000)
        inputText = inputs.get(2);
        cy.wrap(inputText).type('s3d7zGVjiQp6xF#', {force: true});
        cy.wait(1000)
        
    });
    
    cy.contains('span', 'Change password').as('spanConTexto');
    cy.get('@spanConTexto').click();
    cy.wait(2000)
    cy.contains('span', 'Save & close').as('spanConTexto');
    cy.get('@spanConTexto').click();
    cy.wait(2000)
    cy.get('[data-testid="exit-settings"]').click();
    signOut();
    signIn('j.garcia55@uniandes.edu.co', 's3d7zGVjiQp6xF#')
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
```