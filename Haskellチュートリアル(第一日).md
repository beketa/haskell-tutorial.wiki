# 本日の内容

* 環境設定
* Haskellの基礎
* Yesodを使ってみる

# 環境設定

## Haskell Platformインストール

以下のURLからダウンロードしてインストールする。

http://www.haskell.org/platform/

## Yesodのインストール

    $ cabal update
    $ cabal install yesod-platform yesod-bin

パスを追加する。

- Windows: %APPDATA%\cabal\bin
- Mac: $(HOME)/Library/Haskell/bin
- Linux: $(HOME)/.cabal/bin

## エディタの設定

後で時間があるときにやっておいてください。

ghc-modはとても便利なのでインストールしておくとよいでしょう。

    $ cabal install ghc-mod

### Emacs

    (load "haskell-site-file")
    (add-hook 'haskell-mode-hook 'turn-on-haskell-doc-mode)
    (add-hook 'haskell-mode-hook 'turn-on-haskell-indentation)

    (autoload 'ghc-init "ghc" nil t)
    (add-hook 'haskell-mode-hook (lambda () (ghc-init) (flymake-mode)))

### vi

    NeoBundle 'eagletmt/ghcmod-vim'
    let g:haskell_jmacro  = 0
    let g:haskell_conceal = 0
    let g:haskell_multiline_strings = 1

# Haskellの基礎

## Hello, world!

Hello.hs:

    main = print "Hello, world!"

これを読み込んで実行する。

    $ ghci
    GHCi, version 7.6.3: http://www.haskell.org/ghc/  :? for help
    Loading package ghc-prim ... linking ... done.
    Loading package integer-gmp ... linking ... done.
    Loading package base ... linking ... done.
    Prelude> :l Hello.hs
    [1 of 1] Compiling Main             ( Hello.hs, interpreted )
    Ok, modules loaded: Main.
    *Main> main
    "Hello, world!"
    *Main> 

:?でコマンドのヘルプが出る。

## getLine

Hoge.hs:

    main = do
      print "What is your name?"
      name <- getLine
      print ("Hello " ++ name ++ "!")

実行例

    *Main> main
    "What is your name?"
    beketa
    "Hello beketa!"
    *Main> 

練習1

名前を聞いた後にさらに住んでいる街を質問するようにプログラムを変更してください。

## 関数定義

例

    f x y = x*x + y*y
    hello name = "Hello, " ++ name ++ "(^_^)/"

- 関数の先頭は小文字ではじめなければいけない
- 引数に ( ) はいらない

練習2

g(x, y) = x^2 - y^2 - x + y

となるように関数を定義してください。

## 関数呼び出し

例

    f 1 2

- 引数に ( ) はいらない

練習3

printを使ってgに適当な引数を渡した結果を表示するプログラムを書いてください。

## 型

- Haskellの式には必ず型がついている
- 型は :: の後に書ける (必ずしも書かなくてもよい)

例

    z :: Double
    z = 1.5

    f' :: Int -> Int -> Int
    f' x y = x*x + y*y

例2

型の名前が小文字の時は型の変数になる

    h :: Int -> Float
    k :: a -> Int  (任意の型からIntへの関数)
    l :: a -> a    (任意の型から同じ型への関数)

ghciには :t コマンドというものがあり、式の型を確認することができる

練習

- 上に出てきたhello関数の型は何か?
- ghciの :t コマンドを使ってこれまで定義した関数の型を確認して下さい

### 型クラス

    *Main> :t f
    f :: Num a => a -> a -> a

Num a => って?

Numは型クラスと呼ばれるもの

    f x y = x*x + y*y

だったので、* や + が定義されていなければfは定義できない。Numであれば * や + が定義されている。

IntやDoubleはNumのインスタンス。

    f :: Num a => a -> a -> a

は、Numのインスタンスであるような型aについて、a -> a -> a という意味になる。

## $

関数を呼び出しているとどうしても括弧が多くなる。$ を使うと括弧を省略できる。$ 以降を括弧に入れたのと同じ式になる。

    f (g x)

は

    f $ g x

と書ける。

ちなみに、f g x は (f g) x と同じ意味。

練習4

以下の式を括弧を使って書きなおしてください。

    hoge x $ fuga $ piyo y z

以下の式を $ を使って書きなおしてください。

    foo (bar x) (baz qux y)

## リスト

リストの要素は同じ型でなければならない。

例

    [1, 2, 3]
    ["foo", "bar", "baz"]
    []

    1 : [2, 3]    -- [1, 2, 3]と同じ
    1 : 2 : [3]   -- [1, 2, 3]と同じ
    1 : []        -- [1]と同じ

    [1..5]        -- [1, 2, 3, 4, 5]と同じ
    [5, 4..1]     -- [5, 4, 3, 2, 1]と同じ

    [1..]         -- 無限リスト

例2

    head [1, 2, 3]  -->  1
    tail [1, 2, 3]  -->  [2, 3]

    head [1..]      -->  1

head []、tail [] はエラーになります。

例3

    [1, 2] ++ [3, 4]   -- [1, 2, 3, 4]と同じ

## タプル

例

    (1, 2)
    (1, (2, 3))
    ((1, "foo"), ("bar", 4))

例2

    fst (1, (2, 3))  --> 1
    snd (1, (2, 3))  --> (2, 3)


## if

- 必ずelseが必要
- thenとelseの型は同じ

例

    if x < 0 then (- x) else x

## パターンマッチ

リストに関して繰り返し処理をおこなうとき、リストのheadを使ったり、tailを引数にして再帰呼び出しすることが多い。

    myFunc xs = if null xs then [] else foo (head xs) $ myFunc (tail xs)

長い...

これはパターンマッチを使うと以下のように書ける。

    myFunc [] = []                       -- (1)
    myFunc (y : ys) = foo y $ myFunc ys  -- (2)

一つの関数を二行に分けて定義している。

myFunc xsを呼び出すと、xsが[]のときには(1)が呼び出され、xsが[]でないときには(2)が呼び出される。

それぞれ y = head xs、ys = tail xs となる。

## case

パターンマッチにより場合分けができる。

例

    case xs of
      [] -> []
      (y : ys) -> foo y $ bar ys

## let

例

    let x = "hoge"
        y = "fuga"
    in x ++ y

    let x = 2
        y = 3
        f z w = z * z + w * w
    in f x y

## where

例

    x ++ y
      where
        x = "hoge"
        y = "fuga"


## オフサイドルール

Haskellではインデントに意味がある。タブは使わない方がよい。

### トップレベル

トップレベルの定義には全部同じインデントでなければいけない。

    foo x = x

      bar y = y  -- エラーになる

### let, where

letやwhereの定義は同じインデントでなければいけない

    let x = 1
       y = 2  -- エラーになる
    in x + y

    x + y
      where
         x = 2
        y = 1  -- エラーになる

whereで定義しているものを使っている式はwhereよりもインデントが浅くないといけない。

    hoge x = x + y
      where y = 2 + x
        where x = 1    -- エラーになる

    fuga x = x + y
      where y = 2 + x
              where x = 1  -- OK

http://book.realworldhaskell.org/read/defining-types-streamlining-functions.html#deftypes.offside

## 繰り返し(再帰)

Haskellには繰り返しをおこなう構文はないので再帰を使う必要がある(嘘)。

例

リストの中の偶数だけを足す関数

    evenSum [] = 0
    evenSum (x : xs) = (if mod x 2 == 0 then x else 0) + evenSum xs

練習5

リスト中の文字列を改行してつなげる関数unlines'を書いてください。

    unlines' ["abc", "def", "ghi"]  --> "abc\ndef\nghi"

## 繰り返し(高階関数)

### 前置記法と中置記法

演算子に ( ) をつけると普通の関数のように使える。

    1 + 2 は (+) 1 2 と同じ

関数に ` ` をつけると演算子のように使える。

    f 1 2 は 1 `f` 2 と同じ

### foldl、foldr

    foldl f x0 [x1, x2, x3] は (((x0 `f` x1) `f` x2) `f` x3) と同じ。

    foldr f x4 [x1, x2, x3] は (x1 `f` (x2 `f` (x3 `f` x4))) と同じ。

例

    sum' xs = foldl (+) 0 xs

練習6

unlines'をfoldlを使って書いてください。

練習7

evenSumをfoldlを使って書いてください。

## 型の定義

構文1

    data Hoge a b = Fuga a | Piyo Int b | ...

    Hoge : 型構築子
    a, b : 型変数
    Fuga, Piyo : データ構築子 後に型または型変数を引数にとる

例

    -- この定義では型変数はない
    data Shape = Circle Double Double Double | Rect Double Double Double Double

    -- 型構築子とデータ構築子は同じ名前でもいい
    data Point = Point Double Double    

    data Tree a = Leaf a | Node (Tree a) (Tree a)

構文2(レコード構文)

    data Car = Car { company :: String, model :: String, year :: Int }

例2

    Circle 1.0 1.0 1.0
    Point 1.0 1.0

    Node (Leaf 0) (Node (Leaf 1) (Leaf 2))
    Node (Leaf "hoge") (Node (Leaf "fuga") (Leaf "piyo"))

例3

    Car "Ford" "Mustang" 1967
    Car { company = "Ford", year = 1967, model = "Mustang" }

    print $ company car
      where car = Car "Ford" "Mustang" 1967

例4

    -- パターンマッチで値を取り出せる
    getX (Point x y) = x
    getY (Point x y) = y

    case node of
      Leaf v -> ...
      Node left right -> ...

レコード構文の型の値の一部を入れ替えたい場合、以下のような書き方ができる。

    let car = Car "Ford" "Mustang" 1967
        newCar = car { year = 2013 }
    in ...

練習8

Shapeの面積を求める関数を書いてください。


## 型クラスの定義

先ほどのShapeに三角形を追加しようとすると...

    data Shape = Circle ... | Rect ... | Triangle ...  -- 追加

    getArea (Circle ...) = ...
    getArea (Rect ...) = ...
    getArea (Triangle ...) = ...

自分で定義した型にgetAreaを適用できるようにできないか?

型クラス

    class Shape a where
      getArea :: a -> Double

getArea :: Shape a => a -> Double という関数を定義すれば型クラスShapeのインスタンスにすることができる。

インスタンス

    data Circle = Circle Double Double Double

    instance Shape Circle where
      getArea (Circle x y r) = ...

    data Rect = Rect Double Double Double Double

    instance Shape Rect where
      getArea (Rect x y w h) = ...

    data Triangle = Triangle Double Double Double Double Double

    instance Shape Triangle where
      getArea (Triangle x1 y1 x2 w h) = ...

練習9

前に定義したShapeの面積を求める関数をclassとinstanceを使うやり方で書きなおしてください。


## モジュール

モジュールの宣言はファイルの先頭で以下のように書く。

    module Hoge (hoge, fuga, ...) where

関数hoge、fuga、等がエクスポートされる。

ファイル名とモジュール名の関係は以下の通り。

    ファイル名      モジュール名
    Hoge.hs       Hoge
    Fuga/Hoge.hs  Fuga.Hoge

モジュールのインポートは以下のように書く。

    import Hoge                 -- (1)
    import Hoge as H            -- (2)
    import qualified Hoge       -- (3)
    import qualified Hoge as H  -- (4)

(1)の場合、hogeは hoge、Hoge.hoge として呼び出せる。

(2)の場合、hogeは hoge、H.hoge として呼び出せる。

(3)の場合、hogeは Hoge.hoge として呼び出せる。

(4)の場合、hogeは H.hoge として呼び出せる。

練習10

ライブラリのData.Textをインポートし、関数concatを使って文字列を連結するプログラムを書いてください。

ヒント: Data.Textを使う場合、一行目に {-# LANGUAGE OverloadedStrings #-} と書いてください。


# Yesodを使ってみる

yesod initでscaffoldができます。

    $ yesod init

とりあえずDBはsqliteを選んでおいてください。

    $ cabal install --only-dependencies  <- このオプションをつけた方がよい
    $ yesod devel

## ハンドラの追加

    $ yesod add-handler

できたファイルを編集する。

    getSmileR :: String -> Handler Html
    getSmileR text = defaultLayout [whamlet|<h1>#{text ++ " (^_^)/"}|]

参考:

http://localhost:3000/smile/%3Cscript%3Ealert(%22baka%22)%3C%2Fscript%3E

おつかれさまでした。