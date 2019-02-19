# Overview
Introduce "Status" property to the cell control object "Account".

# Valid Values 

|Value|Default|Description|
|:--|:--|:--|
|active|Y|Normal and active account|
|initialized|-|Password is initialized and password change is required|
|suspended|-|temporarily suspended account. Although the credential is kept valid, authentication will always fail. |

## When Account.Status == initailized

When Account.Status == initailized, the cell should behave like below after a successful authentication.

### ROPC flow
Token endpoint issues special access token with some error code like below.

    {
      "code": "PR412-AN-0000",
      "access_token": "PT_sa....afew",
      "url": "https://mycell.personium.example/__mypassword",
      "url": "https://mycell.personium.example/__mypassword"
    }

The issued token can only be used at __mypassword api.

### Code/Implicit Flow
Authz Endpoint GUI will prompt password change.

### After password change
Once the password is changed through Authz Endpoint GUI or __mypassword endpoint,
the status value should changes to active.

Probably new token (representing active status) should be issued.

## How to initialize password

    POST {cellUrl}__account/me
    {initialize}

    200 OK
    {"tentative-password": "o823jk#448af" }

