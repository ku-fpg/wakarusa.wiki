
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
button :: Int -> R (E Bool)    -- 4 buttons
led :: Int -> (E Bool) -> R () -- 4 leds
loop :: R a -> R a
wait :: E Int -> R ()        -- time in ms 
````
and other `E :: * -> *` operations? (Which)




