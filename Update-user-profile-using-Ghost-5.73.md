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