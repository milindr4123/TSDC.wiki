## Escenario construido con Kraken

**my_first.feature**

```javascript
@user4 @web
Scenario: Como usuario creo, edito, y elimino un miembro
  Given I navigate to page "http://localhost:2368/ghost/#/signin"
  And I am logged
  And I wait for 5 seconds
  And I navigate to members section
  And I wait for 5 seconds
  And I navigate to create a member
  When I fill all member fields
  And I navigate to members section
  And I edit a member
  And I navigate to members section
  Then I select the first member 
  And I click settings button
  And I click to delete a member
  And I click to confirm delete a member
```
***
**step.js**
```javascript
Given('I am logged', async function() {
    let identificationElement = await this.driver.$('#identification');
    await identificationElement.setValue(this.email);

    let passwordElement = await this.driver.$('#password');
    await passwordElement.setValue(this.oldPassword);
 
    let element = await this.driver.$('#ember5');
    return await element.click();
})
Given('I navigate to members section', async function() {
    let membersElement = await this.driver.$("a[href='#/members/']");
    return await membersElement.click();
})
Given('I navigate to create a member', async function() {
    let newMemberElement = await this.driver.$('a[href="#/members/new/"]');
    return await newMemberElement.click();
})
When('I fill all member fields', async function() {
    let emailElement = await this.driver.$('#member-email');
    await emailElement.setValue( this.newMemberEmail);

    let userElement = await this.driver.$('#member-name');
    await userElement.setValue(this.newMemberName);

    let labelsElement = await this.driver.$('input[type="search"]');
    await labelsElement.setValue(this.newMemberLabel);
    let addLabelsElement = await this.driver.$('.ember-power-select-options li');
    await addLabelsElement.click();

    let noteElement = await this.driver.$('textarea.gh-member-details-textarea');
    await noteElement.setValue(this.newMemberLabel);

    let saveElement = await this.driver.$('section button[data-test-button="save"]');
    await saveElement.click();
})
When('I edit a member', async function() {
    let membersElement = await this.driver.$("p.gh-members-list-email");
    await membersElement.click();

    let emailElement = await this.driver.$('#member-email');
    await emailElement.setValue( this.newMemberEmail);

    let userElement = await this.driver.$('#member-name');
    await userElement.setValue(this.newMemberName);

    let labelsElement = await this.driver.$('input[type="search"]');
    await labelsElement.setValue(this.newMemberLabel);
    let addLabelsElement = await this.driver.$('.ember-power-select-options li');
    await addLabelsElement.click();

    let noteElement = await this.driver.$('textarea.gh-member-details-textarea');
    await noteElement.setValue(this.newMemberLabel);

    let saveElement = await this.driver.$('section button[data-test-button="save"]');
    await saveElement.click();
})
Then('I select the first member', async function() {
    const memberElement = await this.driver.$('.gh-members-list-name');
    await memberElement.click()
})

Then('I click settings button', async function() {
    let settingsElement = await this.driver.$(".view-actions .gh-btn:not(.gh-btn-primary):not(.gh-btn-blue):not(.gh-btn-green):not(.gh-btn-link)");
    await settingsElement.click();
})
Then('I click to delete a member', async function() {
    let deleteElement = await this.driver.$("button span.red");
    await deleteElement.click();
})
Then('I click to confirm delete a member', async function() {
    let deleteElement = await this.driver.$('button[data-test-button="confirm"]');
    await deleteElement.click();
})
```

## Escenario construido con Cypress

**ghost.feature**

***
**ghost.js**

```javascript

describe('Check delete options from member using Ghost web app', function() {
    it('visits Ghost web app', function() {
        cy.fixture('members').then((members) => {
            cy.wrap(members).each((member) => {
                signIn(member.email, member.password);
                createMember(member.memberName, member.memberEmail);
                deleteFake(member.memberEmail)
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

function openMembersView(){
    cy.get('[data-test-nav="members"]').should('exist').and('be.visible')
    cy.get('[data-test-nav="members"]').click()
    cy.wait(1000)
}

function openNewMemberView(){
    cy.get('a[href="#/members/new/"]').should('exist').and('be.visible')
    cy.get('a[href="#/members/new/"]').click()
    cy.wait(1000)

}

function createMember(name, email){
    openMembersView();
    openNewMemberView();
    cy.get('#member-name').type(name, {force: true})
    cy.wait(1000);
    cy.get('#member-email').type(email, {force: true})
    cy.wait(1000);
    cy.get('[data-test-button="save"]').click();
    cy.wait(2000);
}

function createMemberLabel(name, email, label){
    openMembersView();
    openNewMemberView();
    cy.get('#member-name').type(name, {force: true})
    cy.wait(1000);
    cy.get('#member-email').type(email, {force: true})
    cy.wait(1000);
    cy.get('input[type="search"]').type(label, {force: true})
    cy.wait(1000);
    cy.get('[data-option-index="0"]').click();
    cy.wait(1000);
    cy.get('[data-test-button="save"]').click();
    cy.wait(2000);
}

function editMember(name, email){
    openMembersView()
    cy.contains('p', email).as('pConTexto');
    cy.get('@pConTexto').click();
    cy.wait(1000);
    cy.get('#member-name').type(name, {force: true})
    cy.wait(1000);
    cy.get('[data-test-button="save"]').click();
    cy.wait(2000);
}

function deleteMember(email){
    openMembersView()
    cy.contains('p', email).as('pConTexto');
    cy.get('@pConTexto').click();
    cy.wait(1000)
    cy.get('[data-test-button="member-actions"]').click()
    cy.wait(1000)
    cy.get('[data-test-button="delete-member"]').click();
    cy.wait(1000)
    cy.get('[data-test-button="confirm"]').click();

}

function deleteFake(email) {
    openMembersView()
    cy.contains('p', email).as('pConTexto');
    cy.get('@pConTexto').click();
    cy.wait(1000)
    
    cy.get('[data-test-button="member-actions"]').click()
    cy.wait(1000)
    cy.get('[data-test-button="delete-member"]').click();
    cy.wait(1000)
    cy.get('[data-test-button="cancel"]').click();
    cy.wait(1000)

    cy.get('[data-test-button="member-actions"]').click()
    cy.wait(1000)
    cy.get('[data-test-button="delete-member"]').click();
    cy.wait(1000)
    cy.get('.close').click();

    cy.get('[data-test-button="member-actions"]').click()
    cy.wait(1000)
    cy.get('[data-test-button="delete-member"]').click();
    cy.wait(1000)
    cy.get('[data-test-button="confirm"]').click();
}

function checkByEmail(email){
    openMembersView()
    cy.contains('p', email).as('pConTexto');
    cy.get('@pConTexto').should('exist')
}
```