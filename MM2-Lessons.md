On this page, I will document some things I've learned about MM2/MORK in practice.  They may be very naive as I am working with MM2 without documentation by trial and error.

1. ; denotes comments (as in HE MeTTa)
2. _**exec**_ statements execute once and vanish (over all possible matches, I think). (exec priority (, (match) (match)) (, (out) (out))
3. The priority is lexicographic and can be used to assign names, e.g., (exec (1 meep) ...).
4. Variables are not instantiated if added to other symbols, e.g., "meep$4u".


It seems like "function application" doesn't exist.  This needs to be defined explicitly:

MM2:
  `(kb (: test-fn (-> ⟨term⟩ ⟨term⟩)))`
  `(kb (: ⟨t⟩ ⟨term⟩))`

  `(exec (0 test-app)`
    `(, (ev (: $f (-> $a $b)))`
      `(ev (: $x $a)))`
    `(, (ev (: (@ $f $x) $b))))  ; Try @ operator`

  `(exec (0 test-app2)`
    `(, (ev (: $f (-> $a $b)))`
      `(ev (: $x $a)))`
    `(, (ev (: ($f $x) $b))))  ; Try direct juxtaposition`

  `(exec (0 test-app2)`
    `(, (ev (: $f (-> $a $b)))`
      `(ev (: $x $a)))`
    `(, (ev ($f $x))))`

Output:
`(ev (test-fn (@ test-fn ⟨0⟩)))`
`(ev (test-fn (@ test-fn ⟨t⟩)))`
`(ev (test-fn ⟨0⟩))`
`(ev (test-fn ⟨t⟩))`
`(ev (⟨a2⟩ tt))`
`(ev (: (test-fn (@ test-fn ⟨0⟩)) ⟨term⟩))`
`(ev (: (test-fn (@ test-fn ⟨t⟩)) ⟨term⟩))`
`(ev (: (test-fn ⟨0⟩) ⟨term⟩))`
`(ev (: (test-fn ⟨t⟩) ⟨term⟩))`
`(ev (: (⟨a2⟩ tt) (: (⟨=⟩ (⟨+⟩ ⟨t⟩ ⟨0⟩) ⟨t⟩) ⟨|-⟩)))`
`(ev (: (@ test-fn ⟨0⟩) ⟨term⟩))`
`(ev (: (@ test-fn ⟨t⟩) ⟨term⟩))`
`(ev (: (@ ⟨a2⟩ tt) (: (⟨=⟩ (⟨+⟩ ⟨t⟩ ⟨0⟩) ⟨t⟩) ⟨|-⟩)))`