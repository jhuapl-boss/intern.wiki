# Boss User Management Tutorial

## Introduction

intern allows programmatic user management.  Only users with either the `admin`
role or the `user-manager` role may access the user management functions of
the Boss API.

* `add_user()`
* `get_user()`
* `delete_user()`
* `add_user_role()`
* `get_user_roles()`
* `delete_user_role()`

To list the groups a user belongs to requires either the `admin` role or the `resource-manager` role.
* `get_user_groups()`

## Example

First, let's create a new user.  We'll also retrieve the user's data after
creation to demonstrate how and to show what the returned data looks like.

```python
from intern.remote.boss import BossRemote
from intern.resource.boss.resource import *

rmt = BossRemote()

user = 'jdoe'
rmt.add_user(user, 'John', 'Doe', 'jd@me.com', 'secure_password')

user_data = rmt.get_user(user)
print(user_data)
```

Notice that the Boss does not return the user's password, as you would expect.

Next, let's demonstrate how to add a role to a user.  See the [Boss
documentation](https://docs.theboss.io/v0.5/docs/user-role) for more about user roles.  We'll make John a `resource-manager`.  The `resource-manager` role lets
a user manage the data model.  This includes creation and deletion as well as
assigning permissions to various objects in the data model.

```python
rmt.add_user_role(user, 'resource-manager')

print(rmt.get_user_roles(user))
```

Notice that we also retrieved the roles assigned to John.  Besides the
`resource-manager` role we assigned, John also has role called `default`.  All
users have this role assigned to them.  This role is called 'User' in the Boss
documentation.

Now let's pretend that we didn't want to make John a `resource-manager`, so
let's remove that role.

```python
rmt.delete_user_role(user, 'resource-manager')

print(rmt.get_user_roles(user))
```

Access to resources is based on group membership.  Access control is covered
in detail in the
[Boss Project Auth](https://github.com/jhuapl-boss/intern/wiki/Boss Project Auth Tutorial) tutorial.
intern provides a method to list the user's groups.  As mentioned at the
beginning of the tutorial, this method requires either the `admin` role or the
`resource-manager` role.

```python
print(rmt.get_user_groups(user))
```

Note that John is already a member of the `boss-public` group.  All users are
added to this group by default.

Finally, let's remove John from the Boss.  

```python
rmt.delete_user(user)
```
