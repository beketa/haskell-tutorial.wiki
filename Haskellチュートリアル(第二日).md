# 本日の内容

* 復習
* Haskellの基礎'
* Haskellの応用
* YesodでBlogシステムを作ってみよう(前編)

# 復習

# Haskellの基礎'

## Hoogle

http://www.haskell.org/hoogle/

関数名だけでなく型で検索をしたりすることができます。

## 関数について

### 部分適用

2個以上の引数を取る関数に部分的に引数を与えると関数を作ることができます。

例

    capBy10 = min 10

実行結果

    Prelude> min 10 5
    5
    Prelude> capBy10 5
    5
    Prelude> capBy10 20
    10

演算子に関しても同様に部分適用できます。

    (+ 5)
    (++  " (^_^)/")
    (10 /)

### 無名関数

    \x -> x + 1
    \str -> str ++ " (^_^)/"
    \x y -> x * y + 1

### 関数合成

(f . g) x は f (g x) と同じ。

パラメータを取らずに関数合成だけで関数を定義するやり方をポイントフリースタイルという。

f x = (g . h . i) x は f = g . h . i と同じ。

練習1

* capBy10を無名関数を使って定義してください。
* ポイントフリースタイルで、渡された文字列に" (^_^)/"を追加して出力する関数putSmileStrLnを書いてください。


## モナドの使い方(基本編)

> モナドは値およびその値を使う計算の並びという観点からいえば、計算を構造化する方法です。モナドを使うと、プログラマはひとならびのブロックを使って計算を構築することができます。このブロックはそれ自身計算の並びです。モナドはどのように合成された計算が新しい計算を形成するかを決定します。これにより、要求があるたびに組み合わせを手でコーディングしなければならないプログラマを解放してくれます。

「モナドとは何か」 http://www.sampou.org/haskell/a-a-monads/html/introduction.html#what

この辺はあまり気にしなくてもよい。

### モナドとは

一番始めの方に出てきたプログラム

    main = do
      print "What is your name?"
      name <- getLine
      print ("Hello " ++ name ++ "!")

普通の関数の呼び出しとはかなり異なる。doとは?

それぞれの式に型を書いてみる。

    main :: IO ()
    main = do
      print "What is your name?"      :: IO ()
      name <- getLine                 :: IO String
      print ("Hello " ++ name ++ "!") :: IO ()

doの中に並んでいる式は全て IO なんとか という型でなければいけない。

do全体の型は一番最後の式の型になります。

入力した行を加工して返す関数を書きたいとします。

    getSmilingLine = do
      line <- getLine   :: IO String
      line ++ " (^_^)/" :: String

IO なんとか ではないので型チェックでエラーになります。

    Couldn't match type `[]' with `IO'
    Expected type: IO Char
      Actual type: String
    In a stmt of a 'do' block: line ++ " (^_^)/" :: String

こういうときはreturnという関数を使います。

    getSmilingLine = do
      line <- getLine            :: IO String
      return (line ++ " (^_^)/") :: IO String

IOの場合、do全体の値はdoの中で一番最後の式になります。

IO () 型の値を作りたい時は return () とすればよい。

もう少しreturnについて調べてみる。

    Prelude> :t return
    return :: Monad m => a -> m a

returnの型は *Monad m* => a -> m a

Monadという型クラスのインスタンスHogeについて、return fuga :: Hoge Fuga になります。

実はモナドと呼ばれているものは型クラスだった。

上の例では、IO なんとか が並ぶdoの中で使っているので、return (line ++ " (^_^)/") の型も IO String になっていた。

:iコマンドを使うとIOがMonadのインスタンスであることが確認できます。

    Prelude> :i IO
    newtype IO a
      = GHC.Types.IO (GHC.Prim.State# GHC.Prim.RealWorld
                      -> (# GHC.Prim.State# GHC.Prim.RealWorld, a #))
            -- Defined in `GHC.Types'
    instance Monad IO -- Defined in `GHC.Base'
    instance Functor IO -- Defined in `GHC.Base'

練習2

* Hoogleで型がIO Charである関数を探してください。
* その関数を使って、型がIO Intとなる関数を書いてください。

練習3

    main = do
      print "What is your name?"
      name <- getLine
      print ("Hello " ++ name ++ "!")

この関数を修正して、

* nameが空文字列の場合はエラーメッセージを出力して終了するようにしてください。
* nameが空文字列の場合はエラーメッセージを出力してもう一度名前を聞くようにしてください。


### IO以外のモナド

IOでなくてもMonadのインスタンスであればdoを使うことができます。

Maybeという型もモナドである。

    Prelude> :i Maybe
    data Maybe a = Nothing | Just a 	-- Defined in `Data.Maybe'
    instance Eq a => Eq (Maybe a) -- Defined in `Data.Maybe'
    instance Monad Maybe -- Defined in `Data.Maybe'
    ...

Maybeの場合、do全体の値は、一回でもNothingが出てきたらNothing、そうでなければ最後のJustになる。

*doは必ずしも順番に実行するという意味ではない*

    hoge = do
      Just "Hoge"
      return (1, 2)

    fuga = do
      Just "Hoge"
      Just (1, 2)
      Nothing
      return 10

実行結果

    *Main> hoge
    Just (1,2)
    *Main> fuga
    Nothing

lookup :: Eq a => a -> [(a, b)] -> Maybe b を使ってみる。

    mails = [ ("beketa", "beketa@gmail.com" ), ( "hoge", "hoge@yahoo.co.jp" ) ]
    passwords = [ ("beketa@gmail.com", "fugafuga" ), ( "hoge@yahoo.co.jp", "hogehoge" ) ]

名前からパスワードを探す関数を作りたい。

    lookupPassword name =
      case lookup name mails of
        Nothing -> Nothing
        Just mail -> lookup mail passwords

モナドを使うと多少は短く書ける。

    lookupPasswd name = do
      mail <- lookup name mails
      lookup mail passwords

うまく使えるところであれば便利かも。

### Yesodで出てくるモナド

前回でてきたYesodの例

    getSmileR :: String -> Handler Html
    getSmileR text = defaultLayout [whamlet|<h1>#{text ++ " (^_^)/"}|]

Handlerも実はモナドです。

Yesodのライブラリの関数の例

    lookupCookie :: Text -> Handler (Maybe Text)

    getSession :: Handler SessionMap
    setSession :: Text -> Text -> Handler ()

    notFound :: Handler a

    ※多少ごまかしてます

これらの関数はHandlerの中でしか呼び出せない。逆にHandlerの中でいきなりputStrLnなどを呼び出すこともできない。

練習4

getSmileR関数を変更し、入力された文字列が空の場合はnotFoundを呼び出すようにしてください。


# アプリカティブ

Maybe Intの値が複数あり、それらを使ってIntを入力とする関数で計算したいとします。

    sum3 :: Int -> Int -> Int -> Int
    sum3 x y z = x + y + z

    foo = Just 5
    bar = Just 10
    baz = Just 15

    result :: Maybe Int
    result = do
      x' <- foo
      y' <- bar
      z' <- baz
      return $ sum3 x' y' z'

モナドを使ってもいいが、いちいち値を取り出さないといけないので若干長くなってしまいます。こういう時のためにアプリカティブというものがあります。

    result' :: Maybe Int
    result' = sum3 <$> foo <*> bar <*> baz

MaybeはApplicativeという型クラスのインスタンスでもあるので、<$>、<*> という演算子を使って、あたかも普通の関数適用のようにMaybeの中で関数を適用することができます。

データ構造についても同じことができます。

    data Car = Car Text Text Int deriving Show

    company = Just "Toyota"
    model = Just "Lexus"
    year = 2013

    car :: Maybe Car
    car = Car <$> company <*> model <*> year

こうするとcarは Just (Car "Toyota" "Lexus" 2013) になります。

Maybeに限らず、HogeがApplicativeのインスタンスであれば、Hogeの中で普通の関数やデータ構築子を使うことができます。

便利なのでいろいろなライブラリの型がApplicativeのインスタンスになるように作られています。Yesodでは入出力したい型からフォームを作るときにアプリカティブを使います。(後述)

# Haskellの応用

ここでは、Haskellの入門書では詳しく紹介されていませんが、Yesodでコードを書くと出てくるHaskellの言語仕様を紹介しておきます。だいたいの場合はおまじないとして理解しておけばよいでしょう。

## TemplateHaskell

Haskellの構文をコンパイル時にHaskellコードにより作る仕組み。$(...)で囲まれた部分は通常の式ではなく、Haskellの構文を作る式。

括弧を省略する $ とは違うので注意。

例

    $(widgetFile "myfile")

ここでは、myfile.hamletというファイルを読んで、その中身をHaskellのコードに展開している。

    [whamlet|<h1>#{text ++ " (^_^)/"}|]

のようなものが生成される。要するにインポートの仕組みを自前で作っている。

Haskellコードへの展開はコンパイル時におこなわれるので、ファイルが存在しなかったりするとコンパイルエラーになる。

ログの出力もTemplateHaskellを使って実現されています。

    $(logDebug) "text = " ++ text
    -- $(logInfo), $(logWarn), $(logError) も使える

## QuasiQuotes

    [whamlet|...|]

これもTemplate HaskellのようにHaskellの構文をコンパイル時に作る仕組み。実際には...の部分がHaskellのコードに展開されて置き換えられます。whamletの部分に任意の名前を指定できて、展開の仕方はライブラリで定義できます。


# YesodでBlogシステムを作ってみよう(前編)

## Scaffoldのディレクトリ構造

* config/routes : URLとハンドラを対応付ける
* config/models : DBのテーブル定義
* Handler/ : ハンドラの中身
* templates/ : HTML、CSS、JSのテンプレート

## テンプレート

ビューとコードは分けられる方がよい。

templates/smile.hamletというファイルを以下のように作成する。

    <h1>#{text ++ " (^_^)/"}

そしてハンドラの部分ではそのファイルをインポートするだけにする。

    getSmileR :: String -> Handler Html
    getSmileR text = defaultLayout $(widgetFile "smile")

.hamletファイルではHTML風の記述ができるが、閉じるタグはなく、代わりにインデントでタグの終わりを表現する。

例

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

* $doctype 5 : \<!DOCTYPE html\>を生成
* \#{...} : 中にHaskellの式を書ける。ただしString、Int等の表示可能なもののみ
* \<h1 .page-title\> : \<h1 class="page-title"\>
* @{...} : ハンドラ名等のURLに変換可能な型が書ける。routesに追加した場合は自動的にハンドラ名に対応する型が定義されている
* $if ... $else ... : 条件分岐。その他にも $forall 等の制御構造がある
* ^{...} : 他のテンプレートのインポート

この他に

* \<div \#hoge\> : \<div id="hoge"\>

というのが使える。

詳しくは以下を参照:

http://www.yesodweb.com/book/shakespearean-templates

練習6

* 出力されるHTMLをいろいろと変更してください。
* /smile/ へのリンクを追加してください。

## フォーム

    data Car = Car String String Int

これを入力するフォームを作りたい。

Scaffoldにはデータ型からそれを入出力するフォームの型を作るFormという型構築子が定義されている。

例

    carForm :: Form Car
    carForm = renderDivs $ Car
      <*> areq textField "Company" Nothing
      <$> areq textField "Model" Nothing
      <$> areq intField "Year" Nothing

アプリカティブ!

もう少し細かく見てみる。

    areq :: Field m a              -- textField、intField、passwordField等
            -> FieldSettings site  -- ラベル、ID等が指定できる
                                   -- オーバーロードされているので単なる文字列だとラベルだけになる
            -> Maybe a             -- デフォルト値
            -> AForm m a

areqは必須のフィールド。入力しなくてもいいフィールドはaopt。aoptの場合には対応するフィールドの型はMaybe aでなければならない。

AForm m がアプリカティブになっている。(この場合 m はHandler)

renderDivsの引数の型をきちんと書くと以下のようになる。

    carAForm :: AForm Handler Car
    carAForm = Car
      <$> (areq textField "Company" Nothing :: AForm Handler Text)
      <*> (areq textField "Model" Nothing   :: AForm Handler Text)
      <*> (areq intField "Year" Nothing     :: AForm Handler Int)

aoptの例

    data Phone = Phone Text Text Int (Maybe Text)

    phoneForm :: Html -> MForm Handler (FormResult Phone, Widget)
    phoneForm = renderDivs $ Phone
      <$> areq textField "Company" Nothing
      <*> areq textField "Model" Nothing
      <*> areq intField "Year" Nothing
      <*> aopt textField "Carrier" Nothing

フォームの実行の仕方

runFormPostという関数が用意されている。

    runFormPost :: Form a -> Handler ((FormResult a, Widget), Enctype)

Handlerモナドの中でフォームを引数にこれを渡すと、

* FormResult a : a型のデータ(正常に取れていれば)
* Widget : フォームを表示したもの
* Enctype : UrlEncoded or Multipart

が取れることになる。

例

一個のハンドラで入力と出力を両方やる例。

    postFormTestR :: Handler Html
    postFormTestR = do
      ((result, widget), enctype) <- runFormPost carForm
      case result of
        -- もし値が取れていれば値を表示
        FormSuccess car -> defaultLayout [whamlet|<h1>#{show car}|]
        -- 値が取れていなければ入力用のフォームを表示
        _ -> defaultLayout [whamlet|<form method=post action=@{FormTestR} enctype=#{enctype}>
                                      ^{widget}
                                      <button>Submit
                           |]

練習7

* 自分で定義したデータ構造を入出力するフォームを作ってください。

おつかれさまでした。