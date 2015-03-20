## Introduction ##

One of the design goals of SpaceEZ is to let users write code that invokes Space REST APIs without having to write code to parse/format XML. This is made possible by making SpaceEZ do all the work related to XML parsing and formatting so that it is hidden from the users. We will examine this in more details in this post.

Consider the following XML string that represents the state of the `/api/space/user-management/users` collection on a Space instance:

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<users uri="/api/space/user-management/users" total="2">
  <user uri="/api/space/user-management/users/1149761" href="/api/space/user-management/users/1149761">
    <id>1149761</id>
    <name>bloreuser1</name>
    <first-name>Blore</first-name>
    <last-name>User1</last-name>
    <role-type>ALL_ACCESS</role-type>
    <primary-email>buser1@j.net</primary-email>
    <status>Enabled</status>
    <domains>
        <domain href="/api/space/domain-management/domains/1149740">
            <id>1149740</id>
            <name>Global/Sunnyvale</name>
        </domain>
        <domain href="/api/space/domain-management/domains/1149705">
            <id>1149705</id>
            <name>Global/Apac</name>
        </domain>
    </domains>
    <read-only>false</read-only>
  </user>
  <user uri="/api/space/user-management/users/1149639" href="/api/space/user-management/users/1149639">
    <id>1149639</id>
    <name>rakesh</name>
    <first-name>Rakesh</first-name>
    <last-name>K</last-name>
    <role-type>ALL_ACCESS</role-type>
    <primary-email>rake@juniper.net</primary-email>
    <status>Enabled</status>
    <domains>
        <domain href="/api/space/domain-management/domains/1149617">
            <id>1149617</id>
            <name>Global/rakesh</name>
        </domain>
    </domains>
    <read-only>false</read-only>
  </user>
</users>
```

Let's say you perform a GET on this collection using SpaceEZ and iterate through the list as follows:

```python
users = space.user_management.users.get()
for u in users:
    # Code to process each user
    ...
```

As you can see from the XML, the top-level `users` element contains two `user` elements. Hence the list returned by the GET method will have two objects. Each object will be an instance of the `resource.Resource` class and will contain an XML data element corresponding to the xpath `users/user`. 

## Accessing XML sub-elements whose names are valid Python variable names ##

If an XML sub-element has a name which follows the *variable naming rules* in Python, you can access them like you would access any attribute of a normal Python object using the `.` notation. For example, let's say you want to access the `<name>` and `<id>` sub-elements of each `<user>` object. This is illustrated by the following code snippet that prints out the `name` and `id` of each user.

```python
users = space.user_management.users.get()
for u in users:
    # Code to process each user
    print u.name, u.id
    ...
```

This will generate the following output:

```
bloreuser1 1149761
rakesh 1149639
```

## Accessing XML sub-elements whose names are **not** valid Python variable names ##

Now, let's say we want to print the `first-name` and `last-name` fields of each user as well. Since these fields have hyphenated names we **cannot** use the normal `.` notation to access these fields - that would result in wrong syntax. Instead you can access these fields using the `[]` notation as if these fields were entries in a dictionary with their names as the keys. This is illustrated in the following code snippet:

```python
users = space.user_management.users.get()
for u in users:
    # Code to process each user
    print u.name, u.id, u['first-name'], u['last-name']
    ...
```

This will generate the following output:

```
bloreuser1 1149761 Blore User1
rakesh 1149639 Rakesh K
```

Please note that the `[]` notation can also be used for accessing sub-elements whose names are valid Python variable names - there is no rule preventing that. So for example, you can use `u['name']` instead of `u.name`.

## Accessing XML sub-elements at deeper nested levels ##

XML sub-elements at deeper nested levels can be accessed simply by repeating the `.` and/or `[]` notation and navigating through the containment hierarchy. For example, let's say we want to print the `id` and `name` of each domain that the users are part of. The expression `u.domains.domain` can be used to access the XML elements at the xpath `./domains/domain` contained by each `user` element. Please see below:

```python
users = space.user_management.users.get()
for u in users:
    # Code to process each user
    print "User %s belongs to the following domains:" % u.name
    for d in u.domains.domain:
        print "\tDomain %d, %s" % (d.id, d.name)
    ...
```

This will generate the following output:

```
User bloreuser1 belongs to the following domains:
        Domain 1149740, Global/Sunnyvale
        Domain 1149705, Global/APAC
User rakesh belongs to the following domains:
        Domain 1149617, Global/rakesh

```

Please note that instead of the expression `u.domains.domain` you can also use `u['domains']['domain']` - i.e., use the `[]` notation instead of the `.` notation. 

## Accessing XML attributes ##

You can access XML attributes (e.g. `href`, `uri`, etc.) using the special **get()** method that is defined in the `resource.Resource` class as well as the objects corresponding to XML sub-elements in the contained hierarchy. You pass a single parameter to the **get()** method and that is the name of the attribute you want to access. For example, let's say you want to print the `href` attribute value for each `user` object. This is illustrated by the following code snippet:

```python
users = space.user_management.users.get()
for u in users:
    # Code to process each user
    print u.get('href')
    ...
```

This will generate the following output:

```
/api/space/user-management/users/1149761
/api/space/user-management/users/1149639
```

As another example, take a look at the following code snippet. It prints the value of the `href` attribute for each `domain` that each `user` is part of.

```python
users = space.user_management.users.get()
for u in users:
    # Code to process each user
    print "User %s belongs to the following domains:" % u.name
    for d in u.domains.domain:
        print "\tDomain href=%s" % d.get('href')
    ...
```

This will generate the following output:

```
User bloreuser1 belongs to the following domains:
        Domain href=/api/space/domain-management/domains/1149740
        Domain href=/api/space/domain-management/domains/1149705
User rakesh belongs to the following domains:
        Domain href=/api/space/domain-management/domains/1149617

```
## Explaining some internal details ##

Now is a good time to explain some things that happen behind the scenes. SpaceEZ uses the [lxml.objectify](http://lxml.de/objectify.html) package to parse XML strings and create Python objects out of them. These Python objects are instances of the class [lxml.objectify.ObjectifiedElement](http://lxml.de/api/lxml.objectify.ObjectifiedElement-class.html). Each `resource.Resource` instance has a data member named `_xml_data` that points to the `ObjectifiedElement` object created by parsing its XML state. This is illustrated by the following excerpt from a python shell where we get the first `user` resource from a Space instance and prints the type of its `_xml_data`.

```
rjoyce-mac $ python
>>> from jnpr.space import rest, method
>>> space = rest.Space(url='https://10.204.79.100', user='super', passwd='juniper123')
>>> users = space.user_management.users.get()
>>> users
[<jnpr.space.resource.Resource object at 0x102d6db10>, <jnpr.space.resource.Resource object at 0x102d7a350>]
>>> u = users[0]
>>> type(u._xml_data)
<type 'lxml.objectify.ObjectifiedElement'>
>>> 
```

When you try to access an XML sub-element as a normal python attribute of a `resource.Resource` object using the `.` or `[]` notation, SpaceEZ code will extract the corresponding XML sub-element from `_xml_data`. (This is done by redefining the `__getattr__()` and `__getitem__()` methods in the `resource.Resource` class). The following sequence diagram shows how SpaceEZ works when your code tries to access an XML sub-element using the `.` notation - `user.name` where the variable `user` is a `Resource` instance representing a *user* resource.

![sequence1.png](https://bitbucket.org/repo/9Ageq7/images/1160476930-sequence1.png)

Similarly, the following sequence diagram shows how SpaceEZ works when your code tries to access an XML sub-element using the `[]` notation - `user['first-name']` in this example.

![sequence2.png](https://bitbucket.org/repo/9Ageq7/images/456417464-sequence2.png)

Please note that your code will be getting back the value of the XML sub element represented using an instance of a sub-class of [lxml.objectify.ObjectifiedDataElement](http://lxml.de/api/lxml.objectify.ObjectifiedDataElement-class.html). Since these sub-classes define the hidden methods like `__str__()`,  `__repr__()`, `__add__()`, etc. properly, their instances can be used like normal python values for most purposes. However, if you want the value as a native python `str`, you need to access the `.text` attribute from the object. Similarly these objects also have a `.pyval` attribute which will give the value using the most appropriate python type such as `str`, `int`, `float`, etc. This is illustrated by the following excerpt where we print the value and type of the following:

* u.name
* u.name.text
* u.name.pyval

```python
>>>
>>> u.name, type(u.name)
('bloreuser1', <type 'lxml.objectify.StringElement'>)
>>> u.name.text, type(u.name.text)
('bloreuser1', <type 'str'>)
>>> u.name.pyval, type(u.name.pyval)
('bloreuser1', <type 'str'>)
```

As you can see `u.name` is an instance of the class `lxml.objectify.StringElement` where as `u.name.text` and `u.name.pyval` are instances of `str`. Now, take a look at the following excerpt where we print the value and types of the following:

* u.id
* u.id.text
* u.id.pyval

```python
>>>
>>> u.id, type(u.id)
(1149761, <type 'lxml.objectify.IntElement'>)
>>> u.id.text, type(u.id.text)
('1149761', <type 'str'>)
>>> u.id.pyval, type(u.id.pyval)
(1149761, <type 'int'>)
>>> 
```

As you can see `u.id` is an instance of the class `lxml.objectify.IntElement` where as `u.id.text` is an `str` and `u.id.pyval` is an `int`.