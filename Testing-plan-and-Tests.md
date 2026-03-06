# Testing plan and Tests

## Testing plan

NEEDS DOING

## Tests

### "/"

Test to ensure / path loads (the main site home page)

#### Code
```Kotlin
client.get("/").apply {
  assertEquals(HttpStatusCode.OK, status)
}
```
