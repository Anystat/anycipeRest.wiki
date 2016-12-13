# 0.2.2
**[Feature]:** Added pagination for getAll search. Be default _**entities_count**_ is 10:

`/ingredients/page/{page}?size={entities_count}`

`/receipts/page/{page}?size={entities_count}`
# 0.2.1
**[Feature]:** Search ingredients by categories

`/ingredients/category/{category_name}`

# 0.2
**[Feature]:** Multiple parameters search with json request body to `/receipts/find`:

`{"ingredients":["cucumber", "tomato"]}` 

**[Feature]:** Search receipts and ingredients by symbols:

`/receipts/find/{symbols}`

`/ingredients/find/{symbols}`
# 0.1.1
**[Feature]:** Added multiple parameters search
* `/receipts/find?ingredient[]=var1,var2...`

# 0.1.0
Added base version of service

Available commands:
* `/receipts` - show all receipts
* `/receipts/{name}` - find receipt by name
* `/ingredients` - show all ingredients
* `/ingredients/{name}` - find ingredient by name