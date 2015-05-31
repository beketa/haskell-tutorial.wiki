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

# YesodでBlogシステムを作ってみよう(後編)

## DBの読み書き

config/modelsにテーブルを定義すると勝手に型が定義される。

    Article
      title Text
      date UTCTime
      text Text

こうするとArticle Text UTCTime Textという方が使えるようになる。

SQLのテーブルも定義される。

    CREATE TABLE "article" (
        "id" INTEGER PRIMARY KEY,  -- idが追加される
        "title" VARCHAR NOT NULL,
        "date" TIMESTAMP NOT NULL,
        "text" VARCHAR NOT NULL
    );

DBへのアクセス関数には以下のものがある。

* selectList [where句にあたる条件] [order by, limit等]
* insert
* update

使える演算子などはこちらを参照: http://www.yesodweb.com/book/persistent

これらの関数の型は以下は以下のとおり。

    insert :: val -> YesodDB App (Key val)
    update :: Key val -> [Update val] -> YesodDB App ()
    selectList :: [Filter val] -> [SelectOpt val] -> YesodDB App [Entity val]

YesodDB Appはモナドになっているので、これらはdoの中にも書ける。

YesodDB App型を実行するにはrunDBを使う。

    runDB :: YesodDB App a -> Handler a

runDBの中にdoで複数書くと1つのトランザクションのなかでそれらのクエリが実行されるらしい。

例

    runDB $ insert (Article title currentTime text)
    runDB $ selectList [] [OffsetBy from, LimitTo 2, Desc ArticleDate]

    runDB $ do
      insert (Hoge hoge)
      insert (Fuga fuga)

selectListの戻り値はEntityのリストになっている。これは追加されたキーと値のペアになっている。

    data Entity entity = Entity {entityKey :: Key entity, entityVal :: entity}

値のみを取り出したい時はentityValを適用すればよい。

例

    ...
    result' <- runDB $ selectList [] [OffsetBy from, LimitTo 2, Desc ArticleDate]
               :: Handler [Entity Article]
    let result = map entityVal result'
    ....


練習2

* config/modelsにデータ型の定義を追加してください。
* その型のデータをテーブルにinsertし、insertされたデータをselectするハンドラを書いてください。


## JSON

今まで出てきたハンドラの型は全てHandler Htmlであった。出力されるものがHTMLであったため。

当然ながらJSONも扱うことができる。その場合にはハンドラの方はHandler Valueになる。

Value型を扱うための関数

    fromJSON :: FromJSON a => Value -> Result a
    toJSON :: ToJSON a => a -> Value

    ※fromJSONを使うためには、Import.hsにimport Data.Aesonの記述を追加する必要がある

toJSON hogeとするためには、hogeの型がToJSON型クラスのインスタンスでなければいけない。

インスタンス宣言の仕方

    data Point = Point { x :: Double, y :: Double }

    instance ToJSON Point where
      toJSON (Point x y) = object ["x" .= x, "y" .= y]

演算子 .= の右側の引数の型もToJSON型クラスのインスタンスでなければいけない。

ToJSONクラスのインスタンス定義をサボるやり方

その1

    {-# LANGUAGE DeriveGeneric #-}  -- ファイルの先頭に追加

    ...
    import GHC.Generics
    ...

    data Point = Point { x :: Double, y :: Double } deriving Generic  -- これを追加

    instance ToJSON Point

DeriveGenericによりtoJSONのデフォルトの実装ができるため自分で実装を書かなくてよい。

その2

config/modelsのデータ型の定義のところに"json"と追加する。

    Article json
      title Text
      date UTCTime
      text Text

これだけでArticleがToJSONのインスタンスになる。

ただし、上記のやり方は各フィールドがToJSONのインスタンスでなければ使えない。


## 認証と認可

### 認証

Yesodで作成したScaffoldには認証機能がついている。

config/routeを見ると

    /auth   AuthR   Auth   getAuth

/authにgetAuthというハンドラが対応付けられている。

http://localhost:3000/auth/loginにアクセスするとログイン画面が見られる。

    <a href=@{AuthR LoginR}>Login  -- ログインへのリンク
    <a href=@{AuthR LogoutR}>Logout  -- ログアウトへのリンク

認証のプラグインを追加すると他の認証プロバイダを使ってログインすることができるようになる。

認証のプラグインのリストはFoundation.hsに定義されている。ここのリストに追加すればよい。

    authPlugins _ = [authBrowserId def, authGoogleEmail]

### 認可

Yesod.Authモジュールに以下のような関数が用意されている。

    requireAuth :: Handler (Entity (AuthEntity App))
    maybeAuth :: Handler (Maybe (Entity (AuthEntity App)))

requireAuthは認証されていなければログイン画面にリダイレクトされる。maybeAuthは認証されていなければNothingを返す。

Import.hsでYesod.Authをインポートをしないとハンドラの中では使えないようである。

おつかれさまでした。