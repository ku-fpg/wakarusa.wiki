Have a monad Signal.

    time :: Signal Double
    gpo  :: String -> Bool -> Signal ()
    gpi  :: String -> Signal Bool


Flash the LED:

    do t <- time
       gpo "o0" (odd (round t) :: Int)

Boolean `and` two signals:

    do i0 <- gpi "i0"
       i1 <- gpi "i1"
       gpo "o0" (i0 && i1)

Debounce:


    delay :: Delay -> Expr a -> Signal (Expr a)
    mfix :: (a -> Signal a) -> Signal a

    debounce :: Bool -> Signal Bool
    debounce inp = do
        old <- delay 0.1 inp  -- value a moment ago
        e   <- epsilon out    -- previous value
        out <- return $ if st /= inp && old == inp
               then inp
               else e
        return $ out
inp  

RS232 Tx:

    rs232_tx :: Event Int8 -> Signal Bool
    rs232_tx c = do





