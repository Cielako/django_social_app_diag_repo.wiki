## Basic user 
Typical user that will have access for most of the app features.

Fields for this type:

* **username**
* **email**
* **first_name**
* **is_active**
* **is_banned** - banned user won't use their account 
* **is_staff**
* **is_superuser**
* **last_login**
* **imgs** - field for img storing (max 5)
* **location**
* **about** - short info about user (may be their favourite sentence etc.)
* **age**
* **sex**
* **height**
* **orientation**
* **education**
* **intrests** - user can choose from intrest in db.
* **languages**
* **looking_for** - this field can be extended to (several groups to choose from - like chatrooms etc.)


# Administrator (Inherits from basic user with some exceptions)

* Won't be visible for other users,
* Inbox will have id's of users reported by other users (or just simply add them to other table in database)

# Chat bot 
* User can interact with bot to talk about anything (special learning model to make interesting conversations)

