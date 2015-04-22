# Contents

* Installing
* Haskell Primer
* Getting Started with Yesod

# Installing

## Installing Haskell Platform

Download from the following URL and install:

http://www.haskell.org/platform/

## Installing Yesod

    $ cabal update
    $ cabal install alex happy
    $ cabal install yesod-platform yesod-bin

Add path to $PATH environment variable.

- Mac: $(HOME)/Library/Haskell/bin
- Linux: $(HOME)/.cabal/bin
- Windows: %APPDATA%\cabal\bin

## Setting editor

You may want to configure your text editor for Haskell later.

I recommend you to install ghc-mod. It is very convenient.

    $ cabal install ghc-mod

### Emacs

Install haskell-mode and ghc using package-install or something and add the following settings to .emace.el.

    (add-hook 'haskell-mode-hook
	      '(lambda () (turn-on-haskell-indentation) (interactive-haskell-mode) (ghc-init)))
    (setq haskell-interactive-prompt "λ> ")  ;; same as default value

    (custom-set-variables
      '(haskell-process-suggest-remove-import-lines t)
      '(haskell-process-auto-import-loaded-modules t)
      ;; '(haskell-process-type 'cabal-repl)                                                                            
      '(haskell-process-type 'ghci)
      '(haskell-process-log t))
    (eval-after-load 'haskell-mode '(progn
      (define-key haskell-mode-map (kbd "C-c C-l") 'haskell-process-load-or-reload)
      (define-key haskell-mode-map (kbd "C-c C-z") 'haskell-interactive-switch)
      (define-key haskell-mode-map (kbd "C-c C-n C-t") 'haskell-process-do-type)
      (define-key haskell-mode-map (kbd "C-c C-n C-i") 'haskell-process-do-info)
      (define-key haskell-mode-map (kbd "C-c C-n C-c") 'haskell-process-cabal-build)
      (define-key haskell-mode-map (kbd "C-c C-n c") 'haskell-process-cabal)
      (define-key haskell-mode-map (kbd "SPC") 'haskell-mode-contextual-space)))
    (eval-after-load 'haskell-cabal '(progn
      (define-key haskell-cabal-mode-map (kbd "C-c C-z") 'haskell-interactive-switch)
      (define-key haskell-cabal-mode-map (kbd "C-c C-k") 'haskell-interactive-mode-clear)
      (define-key haskell-cabal-mode-map (kbd "C-c C-c") 'haskell-process-cabal-build)
      (define-key haskell-cabal-mode-map (kbd "C-c c") 'haskell-process-cabal)))

### vi (may be obsolete...)

    NeoBundle 'eagletmt/ghcmod-vim'
    let g:haskell_jmacro  = 0
    let g:haskell_conceal = 0
    let g:haskell_multiline_strings = 1

# Haskell Primer

## Hello, world!

Hello.hs:

    main = print "Hello, world!"

Load this file and run as follows:

    $ ghci
    GHCi, version 7.8.4: http://www.haskell.org/ghc/  :? for help
    Loading package ghc-prim ... linking ... done.
    Loading package integer-gmp ... linking ... done.
    Loading package base ... linking ... done.
    Prelude> :l Hello.hs
    [1 of 1] Compiling Main             ( Hello.hs, interpreted )
    Ok, modules loaded: Main.
    *Main> main
    "Hello, world!"
    *Main> 

You can use :? for help.

## getLine

Hoge.hs:

    main = do
      print "What is your name?"
      name <- getLine
      print ("Hello " ++ name ++ "!")

Example execution

    *Main> main
    "What is your name?"
    beketa
    "Hello beketa!"
    *Main> 

Practice 1

Change this program so that it asks "Where do you live?" after asking your name.

## Function definition

Examples

    f x y = x*x + y*y
    hello name = "Hello, " ++ name ++ "(^_^)/"

- A name of a function must start with a lowercase letter
- You can not use '(' and ')' to specify parameters of a function

Practice 2

Define the following function in Haskell:

g(x, y) = x^2 - y^2 - x + y

## Function call

Example

    f 1 2

- '(' and ')' are not necessary to apply arguments to a function

Practice 3

Write a program using "print" which outputs g of certain arguments.

## Types

- Every Haskell expression has its type.
- You can annotate type after ::. (Though you don't have to write it)

Examples

    z :: Double
    z = 1.5

    f' :: Int -> Int -> Int
    f' x y = x*x + y*y

In Haskell, you can use "'" as a part of a name.

Examples 2

When a name of a type starts with a lowercase letter, it is a type variable.

    h :: Int -> Float
    k :: a -> Int  (k is a function from arbitrary type to Int)
    l :: a -> a    (l is a function from arbitrary type to the same type)

You can see the type of an expression using :t command of ghci.

Practice

- What is a type of hello?
- Show the types of functions defined so far using :t command of ghci.

### Type class

Let's see the type of "f" defined above.

    *Main> :t f
    f :: Num a => a -> a -> a

What is "Num a => "?

Num is a "type class".

Because

    f x y = x*x + y*y

f is not defined for types where * or + is not defined. For a type which is an instance of Num, * and + are defined.

Int and Double are instances of Num.

    f :: Num a => a -> a -> a

means that f is defined for an instance a of Num and its type is a -> a -> a.

## $

Nested function call requires a lot of parenthesis. We can reduce the number of parentheses using "$". Anything appearing after "$" will take precedence over anything that comes before.

Thus

    f (g x)

is the same as

    f $ g x

By the way, f g x is the same as (f g) x.

Practice 4

Write an expression using parenthesis which is the same as the following expression.

    hoge x $ fuga $ piyo y z

Write an expression using "$" which is the same as the following expression.

    foo (bar x) (baz qux y)

## List

Every list elements must be of the same type.

Examples

    [1, 2, 3]
    ["foo", "bar", "baz"]
    []

    1 : [2, 3]    -- same as [1, 2, 3]
    1 : 2 : [3]   -- same as [1, 2, 3]
    1 : []        -- same as [1]

    [1..5]        -- same as [1, 2, 3, 4, 5]
    [5, 4..1]     -- same as [5, 4, 3, 2, 1]

    [1..]         -- infinite list

Examples 2

    head [1, 2, 3]  -->  1
    tail [1, 2, 3]  -->  [2, 3]

    head [1..]      -->  1

head [] and tail [] raise error.

Examples 3

    [1, 2] ++ [3, 4]  -->  [1, 2, 3, 4]

## Tuple

Examples

    (1, 2)
    (1, (2, 3))
    ((1, "foo"), ("bar", 4))

Examples 2

    fst (1, (2, 3))  --> 1
    snd (1, (2, 3))  --> (2, 3)


## if

- There must be else clause
- The type of then clause and else clause must be the same.

Example

    if x < 0 then (- x) else x

## Pattern match

We can iterate over list by using head, tail and recursion as follows:

    myFunc xs = if null xs then [] else foo (head xs) $ myFunc (tail xs)

But it is not very stylish.

We can write the same function using pattern match as follows:

    myFunc [] = []                       -- (1)
    myFunc (y : ys) = foo y $ myFunc ys  -- (2)

a function is defined in two lines.

When we call myFunc xs, if xs is [] then (1) is called and if xs is not [] then (2) is called.

y = head xs, ys = tail xs respectively.

## case

We can write a case expression using pattern match.

Example

    case xs of
      [] -> []
      (y : ys) -> foo y $ bar ys

## let

Example

    let x = "hoge"
        y = "fuga"
    in x ++ y

    let x = 2
        y = 3
        f z w = z * z + w * w
    in f x y

## where

Example

    x ++ y
      where
        x = "hoge"
        y = "fuga"


## Off-side rule

In Haskell, indentation has meaning. I suggest you not to use tab character.

### Top level

Top level definition must be on the same level.

    foo x = x

      bar y = y  -- error

### let, where

Definitions in let or where must be on the same indentation level.

    let x = 1
       y = 2  -- error
    in x + y

    x + y
      where
         x = 2
        y = 1  -- error

An expression which uses something defined in a where clause must be on the shallower level of indentation than the where clause.

    hoge x = x + y
      where y = 2 + x
        where x = 1    -- error

    fuga x = x + y
      where y = 2 + x
              where x = 1  -- OK

http://book.realworldhaskell.org/read/defining-types-streamlining-functions.html#deftypes.offside

## Iteration (Recursion)

Because Haskell does not have construct for iteration, we need to use recursion to do iteration (not true).

Example

A function to add even numbers in a list.

    evenSum [] = 0
    evenSum (x : xs) = (if mod x 2 == 0 then x else 0) + evenSum xs

Practice 5

Write a function "unlines'" which concatenates items in a list while inserting "\n" between items.

    unlines' ["abc", "def", "ghi"]  --> "abc\ndef\nghi"

## Iteration (Combinator)

### Prefix and infix notation

We can use an operator like a function by enclosing it by ( ).

    (+) 1 2  is the same as  1 + 2

We can use a function like an operator by enclosing it by ` `.

    1 `f` 2  is the same as  f 1 2

### foldl and foldr

    foldl f x0 [x1, x2, x3] is (((x0 `f` x1) `f` x2) `f` x3)

    foldr f x4 [x1, x2, x3] is (x1 `f` (x2 `f` (x3 `f` x4)))

Example

    sum' xs = foldl (+) 0 xs

Practice 6

Write "unlines'" using foldl.

Practice 7

Write evenSum using foldl.

## Type definition

Syntax 1

    data Hoge a b = Fuga a | Piyo Int b | ...

    Hoge : Type constructor
    a, b : Type variables
    Fuga, Piyo : Data constructor, which takes types or type variables

Example

    -- In this definition, there is no type variable.
    data Shape = Circle Double Double Double | Rect Double Double Double Double

    -- We can use the same name for type constructor and data constructor.
    data Point = Point Double Double    

    data Tree a = Leaf a | Node (Tree a) (Tree a)

Syntax 2 (Record syntax)

    data Car = Car { company :: String, model :: String, year :: Int }

Example 2

    Circle 1.0 1.0 1.0
    Point 1.0 1.0

    Node (Leaf 0) (Node (Leaf 1) (Leaf 2))
    Node (Leaf "hoge") (Node (Leaf "fuga") (Leaf "piyo"))

Example 3

    Car "Ford" "Mustang" 1967
    Car { company = "Ford", year = 1967, model = "Mustang" }

    print $ company car
      where car = Car "Ford" "Mustang" 1967

Example 4

    -- We can get a value of a field by pattern match
    getX (Point x y) = x
    getY (Point x y) = y

    case node of
      Leaf v -> ...
      Node left right -> ...

To "replace" a field of a value, write as follows:

    let car = Car "Ford" "Mustang" 1967
        newCar = car { year = 2013 }
    in ...

Practice 8

Write a function which calculate area of a share.

## Type class definition

Suppose we would like to add Triangle to Shape.

    data Shape = Circle ... | Rect ... | Triangle ...  -- Add Triangle

    getArea (Circle ...) = ...
    getArea (Rect ...) = ...
    getArea (Triangle ...) = ...

It is OK. But in some cases we don't want to modify existing Shape definition.

Type class

    class Shape a where
      getArea :: a -> Double

By defining getArea :: Shape a => a -> Double for a certain type, we can make the type an instance of Shape.

Instance

    data Circle = Circle Double Double Double

    instance Shape Circle where
      getArea (Circle x y r) = ...

    data Rect = Rect Double Double Double Double

    instance Shape Rect where
      getArea (Rect x y w h) = ...

    data Triangle = Triangle Double Double Double Double Double

    instance Shape Triangle where
      getArea (Triangle x1 y1 x2 w h) = ...

Practice 9

Write a function which calculate area of a share using class and instance.

## Module

Module declaration is written at the top of file as follows:

    module Hoge (hoge, fuga, ...) where

By doing this, hoge, fuga, etc. are exported.

Correspondence of file names and module names.

    File name     Module name
    Hoge.hs       Hoge
    Fuga/Hoge.hs  Fuga.Hoge

A module can be imported as follows:

    import Hoge                 -- (1)
    import Hoge as H            -- (2)
    import qualified Hoge       -- (3)
    import qualified Hoge as H  -- (4)

By (1), hoge can be referred by hoge and Hoge.hoge.

By (2), hoge can be referred by hoge and H.hoge.

By (3), hoge can be referred by Hoge.hoge, not by hoge.

By (4), hoge can be referred by H.hoge.

Practice 10

Import Data.Text and write a function which concatenate texts of type Text defined in Data.Text using a function concat.

Hint: There are two functions "concat" when Data.Text is imported. Use concat of Data.Text.
Write {-# LANGUAGE OverloadedStrings #-} at the first line of the source file when you use Data.Text.

# Getting started with Yesod

We can make a scaffold by yesod init command.

    $ yesod init

Select sqlite for DB for now.

You may need to fix 2 things in the generated scaffold.

- Add "{-# LANGUAGE FlexibleInstances #-}" at the top of Model.hs
- Add "< 2" at the last line of Smile.cabal after "hspec".

cd to the generated directory.

Run the following commands.

    $ cabal sandbox init
    $ cabal install -j --enable-tests --max-backjumps=-1 --reorder-goals --only-dependencies  <- This option is recommended.
    $ yesod devel

## Add handler

    $ yesod add-handler
    Name of route (without trailing R): Smile
    Enter route pattern (ex: /entry/#EntryId): /smile/#String
    Enter space-separated list of methods (ex: GET POST): GET

Edit the generated file.

    getSmileR :: String -> Handler Html
    getSmileR text = defaultLayout [whamlet|<h1>#{text ++ " (^_^)/"}|]

You may want to try the following URL:

http://localhost:3000/smile/%3Cscript%3Ealert(%22Hello,%20world.%22)%3C%2Fscript%3E

That is all for today. Thank you.