# Classes

### Class Properties
Class Properties begin with a uppercase letter then each word after would also begin with a uppercase Letter.

```public string UserId { get; set; } ```

### Variables
Variables **must** be camelCase.

#### Private Variables
Only Private variables **must** begin with a underscore then proceed to be camelCase.

`private IPostRepo _pRepo`

#### Constant Variables
Constant variables should be in All caps. 

`private const int _DISCOUNT_PERCENTAGE = 50%`

### Class Methods
Class Methods begin with a uppercase letter then each word after would also begin with a uppercase letter.

`public Post GetBasePost(int id)`

#### Method Arguments
Arguments should be camelCase.

#### Curly Braces
Curly braces should follow on a newline by themselves.

```
public int add(int a, int b)
{
   return a + b;
}
```

### Code Comments
**All** Classes, Methods, and Properties should at least have a XML summary tag describing it's purpose.
```
///<summary>
///   Description here
///</summary>
```

# HTML & CSS

[Follow this style guide](http://codeguide.co/#css)

