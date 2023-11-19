## Escenario construido con Kraken

**user.feature**

```javascript
Feature: Change password
  
@user1 @web
Scenario: Cambiar passsword de usuario
  Given I navigate to page "http://localhost:3001/ghost/#/signin"
  And I wait for 5 seconds
  And I am logged with version 3
  And I wait for 5 seconds
  And I click user settings
  And I click to go to profile
  And I wait for 3 seconds
  When I put my old password
  And I wait for 3 seconds
  And I put my old password
  And I put my new password
  And I confirm my new password
  And I click to accept change the password
  And I wait for 1 seconds
  And I wait for 2 seconds
  And I click in done button
  And I wait for 1 seconds
  And I click user settings
  And I click to logout
  And I wait for 2 seconds
  Then I login with new credentials
  And I wait for 5 seconds
  And I click user settings
  And I click to go to profile
  And I wait for 3 seconds
  And I put my old password
  And I invert passwords
  And I wait for 3 seconds
  And I put my old password
  And I put my new password
  And I confirm my new password
  And I click to accept change the password
  And I wait for 1 seconds
  And I wait for 2 seconds
  And I click in done button
  And I wait for 2 seconds
```
***
**user.js**

```javascript
When('I click user settings', async function() {
    let profileSettingsElement = await this.driver.$('div.gh-user-avatar.relative');
    await profileSettingsElement.click();
})
When('I click to go to profile', async function() {
    let profileSettingsElement = await this.driver.$$('li[role="presentation"]')[2];
    await profileSettingsElement.click();
    
})
When('I click to change password', async function() {
    let changePasswordElement = await this.driver.$('div.p-8.py-0 div.false button.cursor-pointer.bg-grey-100 span');
    await changePasswordElement.click();
})
When('I put my old password', async function() {
    let passwordsElement = await this.driver.$('#user-password-old');
    await passwordsElement.setValue(this.oldPassword);
})
When('I put my new password', async function() {
    let passwordsElement = await this.driver.$('#user-password-new');
    await passwordsElement.setValue(this.newPassword);
})
When('I confirm my new password', async function() {
    let passwordsElement = await this.driver.$('#user-new-password-verification');
    await passwordsElement.setValue(this.newPassword);
})
When('I click to accept change the password', async function() {
    let changePasswordElement = await this.driver.$('button.button-change-password span');
    await changePasswordElement.click();
})
When('I click to save and close', async function() {
    let changePasswordElement = await this.driver.$('div.p-8.py-6 div.flex.gap-3 button.cursor-pointer.bg-black span');
    await changePasswordElement.click();
})
When('I click in done button', async function() {
    let doneButtonElement = await this.driver.$('header button.gh-btn-blue');
    await doneButtonElement.click();
})
When('I click to logout', async function() {
    let doneButtonElement = await this.driver.$('a[href="#/signout/"]');
    await doneButtonElement.click();
})
Then('I login with new credentials', async function() {
    let identificationElement = await this.driver.$('input[name="identification"]');
    await identificationElement.setValue(this.email);

    let passwordElement = await this.driver.$('input[name="password"]');
    await passwordElement.setValue(this.newPassword);

    let element = await this.driver.$('button[type="submit"]');
    return await element.click();
})
Then('I invert passwords', async function() {
    let auxPassword = this.oldPassword
    this.oldPassword = this.newPassword
    this.newPassword = auxPassword
})
```