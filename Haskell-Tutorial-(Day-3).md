# Contents

* Review
* Haskell Primer''
* Let's Develop Blog System using Yesod (Part 2)

# Review

# Haskell Primer''

Now we can use Handler monad to handle user input. What we want to do next is to add code to do I/O to database to store input data. How can we use IO monad inside Handler monad?

Note that there is no safe function whose type is IO a -> a. It breaks referential transparency. Actually, there is an unsafe function unsafePerfomeIO which can be used to perform I/O in unsafe way.

## How to use monad (Part 2) : Monad Transformer

State monad is a monad which handles state. It is provided as a standard library. State monad takes one type parameter which represent state.

    get :: State a a        -- Gets current state
    put :: a -> State a ()  -- Puts argument to the current state
    
    ※This is simplified for simplicity

We cannot use IO in this monad.

    putGetPrint :: State Int ()
    putGetPrint = do
      put 0     :: State Int ()
      x <- get  :: State Int Int
      print x   :: IO ()  -- Wrong type

This cause type mismatch error.

    Couldn't match type `IO' with `StateT Int Identity'
    Expected type: StateT Int Identity ()
      Actual type: IO ()

    ※As described later, State s is defined as StateT s Identity.

Then how can we handle state while doing I/O? 

To solve this problem, in Haskell library, State monad is not defined directly. Instead, it is defined using StateT, which takes a monad instance as a parameter and adds State monad feature to that monad.

    type State s = StateT s Identity  -- Identity is a monad that does nothing

By using StateT Int IO, instead of State Int (= StateT Int Identity), we can handle state by get and put while doing I/O.

This technique is called monad stack. A type like StateT is called monad transformer.

As you can see, it is still not possible to use IO monad inside StateT a IO (they are different types).

    putGetPrint :: StateT Int IO ()
    putGetPrint = do
      put 0     :: StateT Int IO ()
      x <- get  :: StateT Int IO Int
      print x   :: IO ()  -- We cannot do this

We need a function whose type is IO () -> StateT Int IO ().

For this purpose, we can use liftIO.

    liftIO :: MonadIO m => IO a -> m a

When a monad is built using IO and monad transformers, it is an instance of MonadIO. So we can use this function to StateT Int IO.

    putGetPrint :: StateT Int IO ()
    putGetPrint = do
      put 0            :: StateT Int IO ()
      x <- get         :: StateT Int IO Int
      liftIO $ print x :: StateT Int IO ()

To the contrary, how we can call putGetPrint? Of course we cannot call it inside IO.

    callPutGetPrint = do
      hoge        :: IO Hoge
      putGetPrint :: StateT Int IO ()  -- Wrong type
      fuga        :: IO ()

We need a function whose type is StateT Int IO () -> IO ().

For StateT, runStateT is prepared for this purpose.

    runStateT :: StateT s m a -> s -> m (a, s)

By using this, we can call putGetPrint inside IO.

    callPutGetPrint = do
      hoge                     :: IO Hoge
      runStateT putGetPrint 0  :: IO ((), Int)
      fuga                     :: IO ()

All in all, for a monad transformer SomethinT, a function runSomethingT is prepared. By calling function, we can run stacked monad inside normal monad.

Actually, Handler is defined by transforming IO using HandlerT. So we can call IO functions, such as putStrLn, using liftIO.

### Using Facebook API

Facebook: http://hackage.haskell.org/package/fb-0.14.11/docs/Facebook.html

By calling runYesodFbT, we can run FacebookT Auth Handler monad.

    ...
    mtoken <- getUserAccessToken
    case mtoken of
      Nothing -> redirect ("/" :: Text)
      Just token -> do
        friends <- runYesodFbT $ do
          Pager frnds _ _ <- getUserFriends "me" [] token
          return $ map friendName frnds
    ...

Please see sample code in MonadGacha directory (not available now).

# Let's Develop Blog System using Yesod (Part 2)

## Read from / Write to DB

By defining a table in config/models as follows, Yesod automatically generates a corresponding type.

    Article
      title Text
      date UTCTime
      text Text

This defines a type Article Text UTCTime Text.

This defines an SQL table also.

    CREATE TABLE "article" (
        "id" INTEGER PRIMARY KEY,  -- "id" is added.
        "title" VARCHAR NOT NULL,
        "date" TIMESTAMP NOT NULL,
        "text" VARCHAR NOT NULL
    );

The following funcations can be used to access DB.

* selectList [where clause] [order by, limit, etc.]
* insert
* update

Please see details in: http://www.yesodweb.com/book/persistent

The types of these functions are as follows:

    insert :: val -> YesodDB App (Key val)
    update :: Key val -> [Update val] -> YesodDB App ()
    selectList :: [Filter val] -> [SelectOpt val] -> YesodDB App [Entity val]

YesodDB App is a monad. So we can use these functions in do notations. If we write multiple function calls in a do notation, these queries are executed in one transaction.

To run YesodDB App monad, use runDB.

    runDB :: YesodDB App a -> Handler a

Example.

    runDB $ insert (Article title currentTime text)
    runDB $ selectList [] [OffsetBy from, LimitTo 2, Desc ArticleDate]

    runDB $ do
      insert (Hoge hoge)
      insert (Fuga fuga)

The return value of selectList is a list of Entity. Entity is a pair of a key of an entity and an entity.

    data Entity entity = Entity {entityKey :: Key entity, entityVal :: entity}

If you want to use value only, use entityVal.

Example.

    ...
    result' <- runDB $ selectList [] [OffsetBy from, LimitTo 2, Desc ArticleDate]
               :: Handler [Entity Article]
    let result = map entityVal result'
    ....


Practice 2

* Add data definition to config/models as you like.
* Write a handler that insert data of that type into a table, or select data from a table.


## JSON

All handlers are the same type Handler Html by now. This is because those handlers output HTML. We can output JSON by defining handler whose type is Handler Value.

Functions to handle Value type:

    fromJSON :: FromJSON a => Value -> Result a
    toJSON :: ToJSON a => a -> Value

    ※We need to add "import Data.Aeson" to Import.hs to use fromJSON / toJSON.

To apply a value to toJSON,  its type must be an instance of ToJSON.

For example, if we want to apply a value of Point, define as follows:

    data Point = Point { x :: Double, y :: Double }

    instance ToJSON Point where
      toJSON (Point x y) = object ["x" .= x, "y" .= y]

Note that the type of the right hand side of operator .= should also be an instance of ToJSON.

There are some ways to avoid defining ToJSON instance by hand.

1.

    {-# LANGUAGE DeriveGeneric #-}  -- Add at the begging of file

    ...
    import GHC.Generics
    ...

    data Point = Point { x :: Double, y :: Double } deriving Generic  -- これを追加

    instance ToJSON Point

DeriveGeneric defines the default definition of toJSON.

2.

Add "json" to the data type definition in config/models.

    Article json
      title Text
      date UTCTime
      text Text

This makes Article an instance of ToJSON.

Note that every field of Article must be an instance of ToJSON.


## Authentication and Authorization

### Authentication

A scaffold generated by Yesod has authentication and authorization mechanism.

In config/route,

    /auth   AuthR   Auth   getAuth

/auth is associated with a handler getAuth.

You can access login page by accessing http://localhost:3000/auth/login.

    <a href=@{AuthR LoginR}>Login  -- Link to login
    <a href=@{AuthR LogoutR}>Logout  -- Link to logout

By adding authentication plugin, you can login using other authentication provider.

The list of authentication plugin is defined in Foundation.hs.

    authPlugins _ = [authBrowserId def, authGoogleEmail]

### Authorization

In Yesod.Auth, the following two functions are defined.

    requireAuth :: Handler (Entity (AuthEntity App))
    maybeAuth :: Handler (Maybe (Entity (AuthEntity App)))

When not authenticated, requireAuth redirects to the login page, and maybeAuth returns nothing.

If you want to use it in a handler, import Yesod.Auto in Import.hs.

Thank you.