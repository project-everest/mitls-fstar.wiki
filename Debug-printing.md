This is a guideline on how to write debug printfs in the mitls codebase. 

Turns out, even (especially!) when proving your code, you still need to print what the function is upto to debug it. The current practice is to use `IO.debug_print_string : string -> bool` for this. But please be kind to apps or libraries that are linking to the `mitls.$OBJ` library: they are not expecting your prints to be filling up their stdout/stderr!

To avoid this, please guard your calls to `IO.debug_print_string` with a per-module flag who's default value is false. See `src/tls/KeySchedule.fst`'s `ks_debug` flag, for instance. 


Which debug printfs should I use?
---------------------------------
We said above that "current practice is to use `IO.debug_print_string`". This works for now, but this function is unsound (does IO but pretends to only return bool). It would be better to have a function in `St` or `STEffect`. 

