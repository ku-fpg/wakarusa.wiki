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

    debounce :: Bool -> Signal Bool
    debounce inp = do
        old <- delay 0.1 inp
        st  <- epsilon out
        out <- if st /= inp
               then 
        return (...)
inp  

RS232 Tx:

    rs232_tx :: Event Int8 -> Signal Bool
    rs232_tx c = do





