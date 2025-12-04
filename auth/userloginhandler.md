# UserLoginHandler

## Goals

This `class` handles tasks like:

* user logging,
* processing server feedback (login ok/refused...)
* user registration (server-side)
* advertising user-related-data (base to `user-profile`)

## Code location

Class is located in `/classes/auth/UserLoginHandler.class.js`

## Samples

### Injecting (importing) class

{% tabs %}
{% tab title="JavaScript" %}
```javascript
import 'userLoginHandler' as 'ulh' from 'UserLoginHandlerr';
// or
const ulh = new UserLoginHandler();
```
{% endtab %}

{% tab title="PHP" %}
```php
$ulh = new UserLoginHandler();
```
{% endtab %}
{% endtabs %}

### Sanitizing user name

{% hint style="danger" %}
This feature is **crucial**!
{% endhint %}

{% hint style="info" %}
More on sanitization in JavaScript [here](https://iq.opengenus.org/input-validation-and-sanitization/)
{% endhint %}

{% tabs %}
{% tab title="JavaScript" %}
```javascript
let sanitizedLogin = new sanitizeUserName(){
    let username = $_GET['loginform']['username'];
    let sanitized = ulh.sanitizeUserName(username, 2);
    
    return $_PUT['loginform']['username'];
}
```
{% endtab %}

{% tab title="PHP" %}
```php
public function santizeUserName(){
    $username = $_GET['loginform']['username'];
    $sanitizedName = $ulh->sanitizeUserName($username, 2);
    
    return $_PUT['loginform']['username'];
}
```
{% endtab %}
{% endtabs %}

Why sanitising function takes two arguments? Simply because it needs

* user name,
* degree of sanisization:
  * `1` -> simple
  * `2` -> tiered
  * `3` -> step-sanitization (for **development use only**! Will pause `debugger` at each step achieved)
