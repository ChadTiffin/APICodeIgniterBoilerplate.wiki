This provides a Base Controller with 5 universal endpoints, as well as a basic ORM for CodeIgniter Models. By extending the Base_Controller class into child controllers, you can quickly create a fully functional RESTful endpoint that supports CRUD operations. You can easily create your own additional endpoints by adding CodeIgniter controller methods to that controller.

Create a RESTful Resource like so:

```
<?php
class User extends Base_Controller {
	public $model = "UsersModel";
}
```
NOTE: Resource Controllers must have a matching model. More on Models later.