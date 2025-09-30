On this page, I will document some things I've learned about MM2/MORK in practice.  They may be very naive as I am working with MM2 without documentation by trial and error.

The "code as documentation" can be insepected in [kernel/src/space.rs](https://github.com/trueagi-io/MORK/blob/728e83e3d396ed409be0124167034b43652d68e6/kernel/src/space.rs#L1308) at the interpret function.

## Generic Observations

1. ; denotes comments (as in HE MeTTa)
2. _**exec**_ statements execute once and vanish (over all possible matches, I think). (exec priority (, (match) (match)) (, (out) (out))
3. The priority is lexicographic and can be used to assign names, e.g., (exec (1 meep) ...).
4. Variables are not instantiated if added to other symbols, e.g., "meep$4u".

## Function Application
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

Whereas the following works:
      ```(exec (4 app1)
        (, (ev $a)
            (ev (: $name (-> $a $b))))
        (, (ev $b)
            (debug completed ($name $a) for $b))```

Out: 
`(debug completed (⟨a2⟩ (: ⟨t⟩ ⟨term⟩)) for (: (⟨=⟩ (⟨+⟩ ⟨t⟩ ⟨0⟩) ⟨t⟩) ⟨|-⟩))`
`(ev (: (⟨=⟩ (⟨+⟩ ⟨t⟩ ⟨0⟩) ⟨t⟩) ⟨|-⟩))`

## Space Query Mechanism [Claude]
The [N] notation in queries specifies traversal depth in the tree structure. When you write:

expr!(s, "[2] ev [3] : [3] ⟨->⟩ [3] ⟨=⟩ [3] ⟨+⟩ ⟨t⟩ ⟨0⟩ ⟨t⟩...")

You're telling the space:

* [2] ev - Start at depth 2, match nodes labeled ev
* [3] : - From there, go to depth 3 and match :
* [3] ⟨->⟩ - At depth 3, match ⟨->⟩
* And so on...

The numbers control how deep into the tree structure the matcher traverses from each point.
