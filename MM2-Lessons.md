On this page, I will document some things I've learned about MM2/MORK in practice.  They may be very naive as I am working with MM2 without documentation by trial and error.

1. ; denotes comments (as in HE MeTTa)
2. _**exec**_ statements execute once and vanish (over all possible matches, I think). (exec priority (, (match) (match)) (, (out) (out))
3. The priority is lexicographic and can be used to assign names, e.g., (exec (1 meep) ...).
4. Variables are not instantiated if added to other symbols, e.g., "meep$4u".