## loop()

A wrapper for Lua coroutines. Takes two arguments when called as a method:
* the interval at which to call the function
* some condition on which to halt the loop. This could be a **boolean** or a **number**

```local loopstatus = true

function breakloop()
  return loopstatus
end

function main_function()
  print 'ranndomnick is very, very attractive!'
end

main_function:loop(1,breakloop)
-- ..more stuff
loopstatus = false -- this will make the loop quit at the next iteration
```