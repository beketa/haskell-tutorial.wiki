# Contents

* Review
* Haskell Primer'
* Advanced Haskell
* Let's Develop Blog System using Yesod (Part 1)

# Review

# Haskell Primer'

## Hoogle

http://www.haskell.org/hoogle/

You can search library function not only by name but also by type.

## Hackage

http://hackage.haskell.org/

You can find various modules.

## Function

### Partial application

You can make a function by applying a part of arguments to a function which takes more than 2 arguments.

Example

    atMost10 = min 10

Example execution

    Prelude> min 10 5
    5
    Prelude> atMost10 5
    5
    Prelude> atMost10 20
    10

You can partially apply to operator as well.

    (+ 5)
    (++  " (^_^)/")
    (10 /)

### Anonymous function

You can use "\" as lambda.

    \x -> x + 1
    \str -> str ++ " (^_^)/"
    \x y -> x * y + 1

### Functional composition

(f . g) x  is same as  f (g x).

You can omit parameters if both sides of "=" take the same parameters. Defining a function not using parameters is called _point-free style_.

f = g . h . i  is same as  f x = (g . h . i) x.

Practice 1

* Define atMost10 using lambda.
* Define a function "putSmileStrLn" using point-free style, which appends " (^_^)/" to the input string and outputs.


## How to use monad (Part 1)

> A monad is a way to structure computations in terms of values and sequences of computations using those values. Monads allow the programmer to build up computations using sequential building blocks, which can themselves be sequences of computations. The monad determines how combined computations form a new computation and frees the programmer from having to code the combination manually each time it is required.

"What is a monad?" https://wiki.haskell.org/All_About_Monads#Introduction

You can forget descriptions about monad like this. Let's look at the actual code.

### What is monad?

Remember the first example.

    main = do
      print "What is your name?"
      name <- getLine
      print ("Hello " ++ name ++ "!")

This code is very different from usual function call. What is "do"?

Let's add a type annotation to each expression in "do".

    main :: IO ()
    main = do
      print "What is your name?"      :: IO ()
      name <- getLine                 :: IO String
      print ("Hello " ++ name ++ "!") :: IO ()

All of the expressions in "do" must be of type IO something.

The type of "do" is the type of last expression in "do".

What is "IO"?

You can confirm that IO is an instance of Monad by using :i command of ghci.

    Prelude> :i IO
    newtype IO a
      = GHC.Types.IO (GHC.Prim.State# GHC.Prim.RealWorld
                      -> (# GHC.Prim.State# GHC.Prim.RealWorld, a #))
            -- Defined in `GHC.Types'
    instance Monad IO -- Defined in `GHC.Base'
    instance Functor IO -- Defined in `GHC.Base'

Actually, what is called monad is a type class Monad. What is special about monad is that you can list expressions whose type is an instance of Monad in "do" notation.

Supposes you want to write a function which modifies the input string and returns it.

    getSmilingLine = do
      line <- getLine   :: IO String
      line ++ " (^_^)/" :: String

Because the last expression is not IO something, this function does not pass type checking.

    Couldn't match type `[]' with `IO'
    Expected type: IO Char
      Actual type: String
    In a stmt of a 'do' block: line ++ " (^_^)/" :: String

In this case, you can use a function "return".

    getSmilingLine = do
      line <- getLine            :: IO String
      return (line ++ " (^_^)/") :: IO String

In case of IO, value of whole "do" notation is the value of the last expression.

You can make a value of IO () type by using return ().

Let's confirm the type of return.

    Prelude> :t return
    return :: Monad m => a -> m a

You can see that the type of return is *Monad m* => a -> m a

For any instance Hoge of Monad, return fuga :: Hoge Fuga.

In the above example, because return is used in the list of IO something, type of return (line ++ " (^_^)/") becomes IO String.

Practice 2

* Search a function whose type is IO Char at Hoogle.
* Write a function whose type is IO Int using that function.

Practice 3

    main = do
      print "What is your name?"
      name <- getLine
      print ("Hello " ++ name ++ "!")

Modify this function so that it outputs an error message when the input string is "" and exits.

### Maybe monad

You can use do notation for other instances of Monad even if it is not IO. "Maybe" is one of instances of Monad.

    Prelude> :i Maybe
    data Maybe a = Nothing | Just a 	-- Defined in `Data.Maybe'
    instance Eq a => Eq (Maybe a) -- Defined in `Data.Maybe'
    instance Monad Maybe -- Defined in `Data.Maybe'
    ...

In case of Maybe, value of whole do notation is Nothing if there is any Nothing in do notation, otherwise the value of the last expression.

"do" does not mean expressions are evaluated from top to bottom. Meaning depends on instance of monad.

Example

    hoge = do
      Just "Hoge"
      return (1, 2)

    fuga = do
      Just "Hoge"
      Just (1, 2)
      Nothing
      return 10

Result

    *Main> hoge
    Just (1,2)
    *Main> fuga
    Nothing

You can use lookup :: Eq a => a -> [(a, b)] -> Maybe b in do notation.

    mails = [ ("beketa", "beketa@gmail.com" ), ( "hoge", "hoge@yahoo.co.jp" ) ]
    passwords = [ ("beketa@gmail.com", "fugafuga" ), ( "hoge@yahoo.co.jp", "hogehoge" ) ]

Suppose you would like to write a function to search password from name.

    lookupPassword name =
      case lookup name mails of
        Nothing -> Nothing
        Just mail -> lookup mail passwords

You can write the same function as follows.

    monadicLookupPasswd name = do
      mail <- lookup name mails
      lookup mail passwords

It might be convenient in some cases.

### Monad in Yesod

Remember yesterday's Yesod example.

    getSmileR :: String -> Handler Html
    getSmileR text = defaultLayout [whamlet|<h1>#{text ++ " (^_^)/"}|]

Actually, Handler is an instance of monad.

Examples of Yesod library functions.

    lookupCookie :: Text -> Handler (Maybe Text)

    getSession :: Handler SessionMap
    setSession :: Text -> Text -> Handler ()

    notFound :: Handler a

    ※Precisely speaking, this is not true.

These functions are only usable in Handler monad. On the other hand, we can not use functions of other monad directly other functions monadic functions such as putStr.

Practice 4

Modify getSmileR so that it calls notFound when the input string is empty.

# Applicative

Suppose you need to add have multiple Maybe Int values. Because we already have a function for Int values, you would like to use it.

    sum3 :: Int -> Int -> Int -> Int
    sum3 x y z = x + y + z  -- function for Int values

    foo = Just 5
    bar = Just 10
    baz = Just 15

    result :: Maybe Int
    result = do
      x' <- foo
      y' <- bar
      z' <- baz
      return $ sum3 x' y' z'

You could use monad like this. But even if you use monad, it looks redundant. Applicative can be used in such cases.

    result' :: Maybe Int
    result' = sum3 <$> foo <*> bar <*> baz

Maybe is an instance of Applicative too. We can "apply" Maybe Int values to a function for Int values using <$> and <*> operators.

You can do the similar thing for data structure.

    data Car = Car Text Text Int deriving Show

    company = Just "Toyota"
    model = Just "Lexus"
    year = 2013

    car :: Maybe Car
    car = Car <$> company <*> model <*> year

The value of car is Just (Car "Toyota" "Lexus" 2013).

It is not limited to Maybe. If Hoge is an instance of Applicative, then we can use pure functions and data constructor to make a value of Hoge.

Various libraries define their types as instances of Applicative. In Yesod, we will make a form from a type of values to input or output. (See below for details)

# Advanced Haskell

In this section, I will describe Haskell syntaxes used in Yesod which are usually not described in Haskell introductory books.

## TemplateHaskell

TemplateHaskell is a mechanism which generates a Haskell syntax tree using Haskell code at compile time. An expression enclosed by $(...) generates a Haskell syntax tree.

Note that it is different from "$" which is used to omit parenthesis.

Example

    $(widgetFile "myfile")

If the content of the file "myfile" is as follows

    <h1>#{text ++ " (^_^)/"}

then the following Haskell code is generated.

    [whamlet|<h1>#{text ++ " (^_^)/"}|]

Because Haskell code is generated at compile time, if an included file cannot be read by some reasons, compile error happens.

In Yesod, logging is also implemented using TemplateHaskell.

    $(logDebug) "text = " ++ text
    -- You can also use $(logInfo), $(logWarn) and $(logError).

## QuasiQuotes

    [whamlet|...|]

TemplateHaskell is a mechanism which generates a Haskell syntax tree using Haskell code at compile time. A string enclosed by [whamlet|...|] is parsed by a library function whamlet and generates a Haskell syntax tree. It is used to embed DSL code into Haskell code.

# Let's Develop Blog System using Yesod (Part 1)

## Directory structure of scaffold

* config/routes : Define correspondence between URLs and handlers
* config/models : Define DB tables
* Handler/ : Handlers
* templates/ : Templates of HTML, CSS and JS

## Template

You may want to separate view from code.

You can do that by making a file templates/smile.hamlet as follows.

    <h1>#{text ++ " (^_^)/"}

And import that file from the handler.

    getSmileR :: String -> Handler Html
    getSmileR text = defaultLayout $(widgetFile "smile")

You can use HTML-ish notation in .hamlet file. Blocks are expressed by indentations. There is no closing tag.

Example

    $doctype 5
    <html>
      <head>
        <title>#{pageTitle} - My Site
        <link rel=stylesheet href=@{Stylesheet}>
      <body>
        <h1 .page-title>#{pageTitle}
        <p>Here is a list of your friends:
        $if null friends
          <p>Sorry, I lied, you don't have any friends.
        $else
          <ul>
            $forall Friend name age <- friends
              <li>#{name} (#{age} years old)
        <footer>^{copyright}

* $doctype 5 : Generate \<!DOCTYPE html\>
* \#{...} : You can write a simple Haskell expression inside that is printable like String or Int.
* \<h1 .page-title\> : \<h1 class="page-title"\>
* \<div \#hoge\> : \<div id="hoge"\>
* @{...} : You can write a Haskell expression which can be translated into a URL such as handler added to routes.
* $if ... $else ... : Conditional branch. You can use $forall as well.
* ^{...} : Imports other template.

Please see the following URL for detail:

http://www.yesodweb.com/book/shakespearean-templates

Practice 6

* Modify the template as you like.
* Add a link to /smile/ into the URL.

## Form

Suppose we want to make a form to input a Car.

    data Car = Car Text Text Int deriving Show

In scaffold, there is a data constructor Form which defines a type of form for a given type. 

Example

    carForm :: Form Car
    carForm = renderDivs $ Car
      <$> areq textField "Company" Nothing
      <*> areq textField "Model" Nothing
      <*> areq intField "Year" Nothing

You can define a form to input a Car like this. Please note that it is defined in applicative style.

Let's look at the type of areq.

    areq :: Field m a              -- You can specify textField, intField or passwordField
            -> FieldSettings site  -- You can specify a label or an ID. Because FieldSetting is
                                   -- an instace of IsString, you can specify just a string.
            -> Maybe a             -- Default value
            -> AForm m a

areq is for a required field. For optional field we can use aopt. aopt must be used for a field whose type is Maybe a.

For instance of Monad m, AForm m is an instance of Applicative. (In this case, m is Handler)

Here is an example of aopt.

    data Phone = Phone Text Text Int (Maybe Text)

    phoneForm :: Html -> MForm Handler (FormResult Phone, Widget)
    phoneForm = renderDivs $ Phone
      <$> areq textField "Company" Nothing
      <*> areq textField "Model" Nothing
      <*> areq intField "Year" Nothing
      <*> aopt textField "Carrier" Nothing

### How to run form

There is a function runFormPost.

    runFormPost :: Form a -> Handler ((FormResult a, Widget), Enctype)

You can call this function in Handler monad. You can obtain

* FormResult a : a value of type a (when it is passed from the client)
* Widget : View of form
* Enctype : UrlEncoded or Multipart

Example

You can do input and output in one handler.

    postFormTestR :: Handler Html
    postFormTestR = do
      ((result, widget), enctype) <- runFormPost carForm
      case result of
        -- If you get a value, print it.
        FormSuccess car -> defaultLayout [whamlet|<h1>#{show car}|]
        -- If you don't, print a form to input a value.
        _ -> defaultLayout [whamlet|<form method=post action=@{FormTestR} enctype=#{enctype}>
                                      ^{widget}
                                      <button>Submit
                           |]

Practice 7

* Define a data structure and make a form to input a value of it.

That is all for today. Thank you.
