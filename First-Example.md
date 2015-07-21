
##### API

Shallow

````
send :: R a -> IO a
button :: Int -> R Bool    -- 4 buttons
led :: Int -> Bool -> R () -- 4 leds
loop :: R a -> R a
wait :: Int -> R ()        -- time in ms 
````

Deep

````
data E a = ...
send :: R a -> IO a
buttonE :: Int -> R (E Bool)    -- 4 buttons
ledE :: Int -> (E Bool) -> R () -- 4 leds
loop :: R a -> R a
waitE :: E Int -> R ()        -- time in ms 
````
and other `E :: * -> *` operations? (Which)

##### Rewrites

````
lift :: a -> E a   -- lift a Haskell computation into a remote Expression
eval :: E a -> R a -- Evaluate a remote expression
````

Now, primitives can translate between them.

###### Normalization:

LHS | RHS
----|-----
p`r <- button n i` | `rE <- buttonE n i ; r <- eval rE`
`led n i`         | ledE n (lift i)




