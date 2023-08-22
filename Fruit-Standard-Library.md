```
~ true (\x \y x)
~ false(\x \y y)

~ 0 (\f \x x)
~ succ  (\n \f \x (n f x))
~ : succ
~ + (\n \f \x (n f x))
~ * (\m \n (m (+ n) 0)
~ ^ (\b \e (e b))
~ ; (\x \f (f x)) 
~ pred (\n \f \x (n (\g\h h (g f)) (\u x) (\u u)))
~ - (\m \n (n PRED m))
~ & (\p \q (p q p))
~ | (\p \q (p p q))
~ ! (\p \a \b (p b a))
```
