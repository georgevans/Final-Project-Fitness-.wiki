# Coding Standards 

## Purpose

This document defines the coding standards we used in the project to maintain reliability and improve the readability of the code, as well as ensure consistency in our codebase.

## Naming conventions

### Variables

**Rule:** camelCase

Good example:
```Kotlin
val userName: String
```

Bad example:
```Kotlin
val UserName: String
```

Boolean variables should also sound like questions:
- isActive
- hasPermission

### Functions

**Rule:** underscores_between_each_word starting with verb

Good example:
```Kotlin
fun calculate_total_calories()
fun validate_user_input()
```

Bad example:
```Kotlin
fun calories()
fun userValidation()
```

### Classes

**Rule:** Use PascalCase

Good example:
```Kotlin
class UserAccount
```

Bad example:
```Kotlin
class userAccount
```

### Constants

**Rule:** User UPPERCASE

Good example:
```Kotlin
const val MAX_LOGIN_ATTEMPTS = 5
```

### Packages

**Rule:** User lowercase

Good example:
```Kotlin
com.projectname.routes
com.projectname.services
com.projectname.models
```
