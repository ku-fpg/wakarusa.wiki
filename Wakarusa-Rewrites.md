These are a list of Wakarusa Rewrites

````.haskell
data E a = ... the expression language ...
data R a = ... the underlying monad ...

lift :: a -> E a   -- lift a Haskell computation into a remote Expression
eval :: E a -> R a -- Evaluate a remote expression, no other effect

button :: Int -> R Bool    -- 4 buttons
led :: Int -> Bool -> R () -- 4 leds
````

LHS | RHS | Notes
----|-----|-----
`r <- button n` | `r <- do { rE <- buttonE n;eval rE}` | expose `E` version of `button`<BR>Note: `n` is not stage-able.
`led n i`         | ledE n (lift i) | expose `E` version of `led`<BR>and force `lift` on `i`.
`lift (not b)` | `notB (liftB b)`  | stage `not` into the remote evaluator.
`lift b`        | `bE`              | if `b <- eval bE`;<BR>implies that `b` is available on the remote site.

Notes: We need the monad laws to expose the `rE` intermediate value (or do we?).

````
R[[ PRIM |] = PRIM
R[[ m1 >>= k |] = R[[m1]] >>= \ v -> R [[k v]]
R[[ return () |] = return ()


R[[ if e then e1 else e2 }]] = caseB (lift e) R[[e1]] R[[e2]]
````





