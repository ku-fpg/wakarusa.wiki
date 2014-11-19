Have a monad Signal.

    time :: Signal Double
    gpo  :: String -> Bool -> Signal ()
    gpi  :: String -> Signal Bool


Flash the LED:

    do t <- time
       gpo "o0" (odd (round t) :: Int)


