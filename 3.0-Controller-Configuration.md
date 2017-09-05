Defining the Model
------------------
In the controller, hook up the controllers model by setting a public property $model with a string of the model name.
```
<?php
<?php
class User extends Base_Controller {
	public $model = "UsersModel";
}

```
Excluding Fields
----------------
You can easily exclude database fields from being sent to the front end (like password hashes, ids, etc) by adding the field names to a public property called $api_excluded_fields
```
<?php
class User extends Base_Controller {
	public $api_excluded_fields = ["password","id"];
}
```
Hiding Certain Auto-Exposed Endpoints
-----------------------------------
You can prevent some of the pre-build endpoints from being exposed to the front end by adding them to the $hidden_methods property array. For example if you did not want to allow a delete endpoint on the User resource, you would do the following:
```
<?php
class User extends Base_Controller {
	public $hidden_methods = ["delete"];
}
```
Creating Your Own Additional Endpoints
--------------------------------------
Of course you can create additional endpoints easily by just adding your own methods to the Resource Controller, just like you would normally do in CodeIgniter.