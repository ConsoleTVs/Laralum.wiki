## Master Form Configuration

The master form configuration can be found here ```https://github.com/ConsoleTVs/Laralum/blob/master/app/Http/Controllers/Laralum/Data/Data.php```

This file contains a very powerfull configuration for Laralum master form

## What is it?

The Master Form transforms all the table columns into fancy human readable fields to edit into Laralum

## Configuration

For example, if your users table requires a column called ```age``` and you want it available to edit in Laralum, you'll need to edit the ```users``` Master Form Configuration. To do such, look for the ```users``` index in the configuration array:

```
'users' =>  [
        'table'     =>  'users',
        'create'    =>  [
            'hidden'            =>  ['id', 'su', 'active', 'banned', 'register_ip', 'activation_key', 'locale', 'remember_token', 'created_at', 'updated_at'],
            'default_random'    =>  ['password'],
            'confirmed'         =>  ['password'],
            'encrypted'         =>  [],
            'hashed'            =>  ['password'],
            'masked'            =>  ['password'],
            'code'              =>  [],
            'wysiwyg'           =>  [],
            'validator'         =>  [
                'name'              => 'required|max:255',
                'email'             => 'required|email|unique:users',
                'password'          => 'confirmed|min:6',
                'country_code'      => 'required',
            ],
        ],
        'edit'      =>  [
            'hidden'            =>  ['id', 'su', 'email', 'register_ip', 'activation_key', 'locale', 'remember_token', 'created_at', 'updated_at'],
            'su_hidden'         =>  ['name', 'active', 'banned', 'password', 'country_code'],
            'empty'             =>  ['password'],
            'default_random'    =>  [],
            'confirmed'         =>  ['password'],
            'encrypted'         =>  [],
            'hashed'            =>  ['password'],
            'masked'            =>  ['password'],
            'code'              =>  [],
            'wysiwyg'           =>  [],
            'validator'         =>  [
                'name'              => 'sometimes|required|max:255',
                'password'          => 'sometimes|confirmed|min:6',
                'country_code'      => 'sometimes|required',
            ],
        ],
    ],
```

There are lots of configurations but fear not!

All the fields are explained in the file:

```
/*
+---------------------------------------------------------------------------+
| Laralum Data Configuration												|
+---------------------------------------------------------------------------+
|                                                               			|
| * Available settings:                  									|
|																			|
| table: The table name 												    +-------------+
| hidden: Columns that will not be displayed in the edit form, and they won't be updated +----------------------------+
| empty: Columns that will not have their current value when editing them (eg: password field is hidden in the model) |
| confirmed: fields that will need to be confirmed twice                                                              +-+
| encrypted: Fields that will be encrypted using: Crypt::encrypt(); when they are saved and decrypted when editing them +---------------------------+
| hashed: Fields that will be hashed when they are saved in the database, will be empty on editing, and if saved as empty they will not be modified |
| masked: Fields that will be displayed as a type='password', so their content when beeing modified won't be visible +------------------------------+
| default_random: Fields that if no data is set, they will be randomly generated (10 characters) +-------------------+
| su_hidden: Columns that will be added to the hidden array if the user is su +------------------+
| code: Fields that can be edited using a code editor                       +-+
| wysiwyg: Fields that can be edited using a wysiwyg editor                 |
| validator: validator settings when executing: $this->validate();          |
| relations: a relationship between a column and a table, or a dropdown     |
|																			|
| Note: Do not change the first index               						|
|																			|
+---------------------------------------------------------------------------+
|																			|
| This file allows you to setup all the information                         |
| to be able to manage your app without problems            				|
|																			|
+---------------------------------------------------------------------------+
*/
```

You simply need to add the column to the group you wish and it will be correctly formated to be shown.


## Relationships

More complex settings can be found by using the "relationships"

Relationships are made to link tables or dropdowns to the column. For example:

In our ```user_settings``` table we make use of a dropdown and we make use of a realtionshop object:

```
'users_settings' => [
        'table' =>  'users_settings',
        'edit'      =>  [
            'hidden'            =>  ['id', 'created_at', 'updated_at'],
            'empty'             =>  [],
            'default_random'    =>  [],
            'confirmed'         =>  [],
            'encrypted'         =>  [],
            'hashed'            =>  [],
            'masked'            =>  [],
            'code'              =>  [],
            'wysiwyg'           =>  [],
            'relations'         =>  [
                    'default_role'  =>  [
                        'data'  =>  Laralum::roles(),
                        'value' =>  'id',
                        'show'  =>  'name',
                    ],
                    'default_active'    =>  [
                        'data'  =>  Laralum::dropdown('users_default_active'),
                        'value' =>  'value',
                        'show'  =>  'show',
                    ],
            ],
            'validator'         =>  [
                'default_role'      => 'sometimes|required',
                'location'          => 'sometimes|required',
                'register_enabled'  => 'sometimes|required',
                'default_active'    => 'sometimes|required',
                'welcome_email'     => 'sometimes|required',
            ],
        ],
    ],
```

Inside the relationship each array key will be the column and inside of it you must specify the data, the value and the show

*data* contains an object, for example ```Laralum::roles()``` will return the same as ```App\Role::all()```

*value* is the column of the selected input that will be stored into the database

*show* is the column of the selected input that will be shown to the administrator in the master form

## Using dropdowns

Dropdowns are used to force a column to have x values.

For example, imagine a column called ```my_column``` that can only have ```1``` ```2``` ```3``` as posible values.

Instead of showing the field and manually change that you can make use of the relationship using dropdowns

create your own dropdown here: ```app/Http/Controllers/Laralum/Data/Dropdowns.php``` 

Example:

```
'my_dropdown'  =>  [
        //Add all dropdown options
        [
            'value'     =>  1,
            'show'      =>  "My first option",
        ],
        [
            'value'     =>  2,
            'show'      =>  "My second option",
        ],
        [
            'value'     =>  3,
            'show'      =>  "My third option",
        ],
    ],
```

After it's done you just need to call it into the relationship's array:

```
'my_column'    =>  [
                        'data'  =>  Laralum::dropdown('my_dropdown'),
                        'value' =>  'value',
                        'show'  =>  'show',
                    ],
```