# 本日の内容

* 復習
* Haskellの基礎''
* YesodでBlogシステムを作ってみよう(後編)

# 復習

# Haskellの基礎''

## モナドの使い方(応用編)

状態を扱うStateモナドというものがある。これは State ほげ でモナドとなることに注意。

    get :: State a a        -- 現在の状態を取得する
    put :: a -> State a ()  -- 引数を現在の状態に保存する
    
    ※多少ごまかしてます

しかしこれはIOと組み合わせて使うことができない。

    putAndGet :: State Int ()
    putAndGet = do
      put 0     :: State Int ()
      x <- get  :: State Int Int
      print x   :: IO ()

型が違うので当然エラーになる。

    Couldn't match type `IO' with `StateT Int Identity'
    Expected type: StateT Int Identity ()
      Actual type: IO ()

    ※後述のように State s = StateT s Identity として定義されている

このような問題を解決するためStateモナドを直接定義するのではなく、モナドのインスタンスをパラメタとして受け取って、Stateモナドの機能を追加するStateTという型を用意し、これを元にStateモナドを定義している。

    type State s = StateT s Identity  -- Identityは何もしないモナド

State Int (= StateT Int Identity)ではなく、StateT Int IOであれば、get、putを使いつつIOの機能も使うことができる。

こうした技法をモナドの積み上げ、StateTのような型のことをモナド変換子という。

しかしさすがにそのまま使うことはできない。

    putAndGet :: StateT Int IO ()
    putAndGet = do
      put 0     :: StateT Int IO ()
      x <- get  :: StateT Int IO Int
      print x   :: IO ()  -- そのままではだめ

IO () -> StateT Int IO () という関数が必要。

こういうときはliftIOという関数を使う。

    liftIO :: MonadIO m => IO a -> m a

中にIOが入っているモナドであればMonadIOクラスのインスタンスになっているので、StateT Int IO に対しても使うことができる。

    putAndGet :: StateT Int IO ()
    putAndGet = do
      put 0            :: StateT Int IO ()
      x <- get         :: StateT Int IO Int
      liftIO $ print x :: StateT Int IO ()

積み上げたモナドの実行の仕方

putAndGetはどうやって呼び出せばよいか? 当然IOの中でそのまま呼び出すことはできない。

    callPutAndGet = do
      hoge      :: IO Hoge
      putAndGet :: StateT Int IO ()
      fuga      :: IO ()

StateT Int IO () -> IO () となるような関数が必要。
      
StateT関数に対してはrunStateT関数が用意されている。

    runStateT :: StateT s m a -> s -> m (a, s)

これをつかうとputAndGetを呼び出すことができる。

    callPutAndGet = do
      hoge                   :: IO Hoge
      runStateT putAndGet 0  :: IO ((), Int)
      fuga                   :: IO ()

だいたい、なんとかT というモナド変換子に対しては runなんとかT という関数が用意されているのでこれを呼び出せば通常のモナドの中で合成したモナドを実行することができる。

これは定番の手法なので覚えておくとよいでしょう。

実は、HandlerもIOをHandlerTで変換して定義されている。liftIOを使えばputStrLnを呼び出すこともできる。

### Facebook APIの使い方

Facebook: http://hackage.haskell.org/package/fb-0.14.11/docs/Facebook.html

runYesodFbTの中でFacebookT Auth Handlerモナドを使うことができる。

    ...
    mtoken <- getUserAccessToken
    case mtoken of
      Nothing -> redirect ("/" :: Text)
      Just token -> do
        friends <- runYesodFbT $ do
          Pager frnds _ _ <- getUserFriends "me" [] token
          return $ map friendName frnds
    ...

詳しくはMonadGachaのサンプルを参照。

練習1

getSmileR関数を変更し、標準出力にtextを表示するように変更してください。

(実際にはログを出力する仕組みが用意されているのであまり標準出力は使わない)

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