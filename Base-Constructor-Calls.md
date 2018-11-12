Löpül Bodon suggests to call base constructor even if it is redundant.

```
Examples

BD_User() : base() { } // Base is TBA_User class
TBA_User() : base() { } // Base is LB_BaseObject
```