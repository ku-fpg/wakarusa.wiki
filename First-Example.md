
##### API

Shallow

````
send :: R a -> IO a
button :: Int -> R Bool    -- 4 buttons
led :: Int -> Bool -> R () -- 4 leds
loop :: R a -> R a
wait :: Int -> R ()        -- time in ms 
````

Example: (this is where we start)

````
send $ do
  loop $ do 
     b <- button 0
     led 0 b
     led 1 (not b)
     wait 100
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

```
notB :: E Bool -> E Bool
```

Example: (this is where we want to end up, **because we can completely reify this whole program**)

````
send $ do
  loop $ do 
     b <- buttonE 0
     ledE 0 b
     ledE 1 (notB b)
     wait 100
````

##### Rewrites

````
lift :: a -> E a   -- lift a Haskell computation into a remote Expression
eval :: E a -> R a -- Evaluate a remote expression
````

Now, primitives can translate between them.


Example: (start)

````
send $ do
  loop $ do 
     b <- button 0
     led 0 b
     led 1 (not b)
     wait 100
````

###### Normalization:

LHS | RHS
----|-----
`r <- button n i` | `rE <- buttonE n i ; r <- eval rE`
`led n i`         | ledE n (lift i)


Example:

````
send $ do
  loop $ do 
     bE <- buttonE 0
     b <- eval bE
     ledE 0 (lift b)
     ledE 1 (lift (not b))
     wait 100
````

###### Moving Lifts:

Now, we push the lifts.

LHS | RHS | Notes
----|-----|-------
`lift (not b)` | `notB (liftB b)`
`lift b`        | `bE`              | if `b <- eval bE`

````
send $ do
  loop $ do 
     bE <- buttonE 0
     b <- eval bE
     ledE 0 bE
     ledE 1 (notB bE)
     wait 100
````

Now, we can remove the dead `eval`.

LHS | RHS | Notes
----|-----|-------
`b <- eval bE`   | - | if `b` is never used.<BR>Implies that `eval`'s only effect is<BR>evaluation of the expression `bE`.

````
send $ do
  loop $ do 
     bE <- buttonE 0
     ledE 0 bE
     ledE 1 (notB bE)
     wait 100
````

This is a deep embedding.

#### Simulator API

Here is a possible simulator API.

````
send :: Session -> R a -> IO a

data Event = Up | Down
data Session = Session [ (Int,Int,Event) ] -- time of event, button, event
```

Example session
```
> send (Session [(300,0,Down),(500,0,Up)]) $ loop $ do    
>      b <- button 0
>     led 0 b
>     led 1 (not b)
>     wait 100

<0> 0:o 1:# 2:o 3:o
<0>waiting 100
<100> 0:o 1:# 2:o 3:o
<100>waiting 100
<200> 0:o 1:# 2:o 3:o
<200>waiting 100
<300>button #0 Down
<300> 0:# 1:o 2:o 3:o
<300>waiting 100
<400> 0:# 1:o 2:o 3:o
<400>waiting 100
<500>button #0 Up
<500> 0:o 1:# 2:o 3:o
<400>waiting 100
````








