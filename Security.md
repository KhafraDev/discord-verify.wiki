# Intro
When talking to friends on personal topics, you should wish for privacy. Discord is trusted with much more information than it should be, while taking no precautions to prevent breaches or invasive techniques.

# 2FA ("Two factor authentication")

* When viewing your backup codes, which is already dangerous enough as-is, your device makes a POST request to ``https://discordapp.com/api/v6/users/@me/mfa/codes`` with a request body of:
```js 
{"password":"password","regenerate":false}
```
* Backup codes, which allow complete access to an account, can be retrieved given the account's password. Not only this, the password is sent in plaintext, which is sadly enough standard practice for Discord.
* The request response is a JSON object containing every code.
```js
{"backup_codes": [
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}, 
    {"code": "code", "consumed": null, "user_id": "ID"}
]}
```