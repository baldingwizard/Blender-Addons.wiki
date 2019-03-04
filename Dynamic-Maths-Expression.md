The Dynamic Maths Expression add-on provides a means to enter a mathematical expression which is then parsed to generate a node group built up of standard maths nodes to implement that expression. It is available within the Node Editor 'Add' menu as 'Maths Expression'. On selecting the menu option you'll be presented with a popup window prompting for you to enter your expression.

![Add Expression](https://github.com/baldingwizard/https://github.com/baldingwizard/Blender-Addons/blob/master/wiki.images/MathsExpression/menuoption%20-%20new.png-Addons/blob/master/wiki.images/MathsExpression/a%2Bb.png)

For example, entering the expression 'a+b' will result in a node with two inputs ('a' and 'b'), outputting a single value that is the mathematical sum of 'a' and 'b'.

![Enter Expression Dialog](https://github.com/baldingwizard/Blender-Addons/blob/master/wiki.images/MathsExpression/enter%20expression.png)

![Expression 'a+b'](https://github.com/baldingwizard/Blender-Addons/blob/master/wiki.images/MathsExpression/a%2Bb.png)

The following standard mathematical operations are implemented :

* Addition `a+b`
* Subtraction `a-b`
* Multiplication `a*b`
* Division `a/b`
* Power `a**b`

The following standard functions are implemented :

* Sine `sin(x)`
* Cosine `cos(x)`
* Tangent `tan(x)`
* Arcsine `asin(x)`
* Arccosine `acos(x)`
* Arctangent `atan(x)`
* Absolute `abs(x)`
* Round `round(x,y)`
* Maximum `max(x,y)`
* Minimum `min(x,y)`
* Modulo `mod(x,y)`
* Log `log(x,y)`

The following 'comparators' are also permitted. These return False (0) or True (1) based on the input values :

* Greater Than `x>y`
* Less Than `x<y`
* Greater Than or Equals `x>=y`
* Less Than or Equals `x<=y`
* Equals `x==y`
* Maximum `max(x,y)`
* Minimum `min(x,y)`

In addition, the following extended function is provided. This is implemented by automatically expanding to implement the function by combining the above functions and operations :

* atan2 `atan2(x,y)` 

Any of the above functions, operators and comparators can be combined into a single expression and standard operator precedence rules should be followed - ie, power takes precedence over multiplication and division, which take precedence over addition and subtraction. Comparators (ie, >, <, >=, <=, ==) take least precedence. The expression can also include brackets to indicate overriding the operator precedence.

The expression can be edited using the Edit button of the custom node created with the node group. The node group is compatible with GPU rendering (since it only uses 'standard' Maths nodes) and can be exported to use in a Blend file independently of the add-on.

![Edit expression](https://github.com/baldingwizard/Blender-Addons/blob/master/wiki.images/MathsExpression/more%20complicated%20expression.png)