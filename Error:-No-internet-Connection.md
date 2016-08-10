## Problem
This error can occur if you've requesting the Manifest from an insecure HTTP URL.

## Solution
Here's a small screenshot to make it more visual. 

And a more precise "how to":

1. use "+" to create an entry.
2. set it as Dictionary entry. 
3. Type "NSAllowsArbitraryLoads" in its name (left); It becomes automatically "App Transport Security Settings" 
4. use its "+" to add an item (in this dictionary).
5. rename the "item" as "NSAllowsArbitraryLoads".
6. select Boolean as its type of item.
7. choose YES as value for this boolean stuff.

And it works!

But remains insecure. I guess that the perfect thing would be to change the server side of the Baker system to allow these https request....
![capture d ecran 2016-01-30 a 12 25 07](https://cloud.githubusercontent.com/assets/8971320/12695407/62abeed4-c74d-11e5-921b-0b68e5ecf7eb.png)

Cheers, friends!