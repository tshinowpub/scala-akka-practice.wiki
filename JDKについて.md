## JDKの選び方
各JDKの種類は以下の記事を参考にする。基本的には大きく分けると企業がサポートしているものとコミュニティがサポートしているものがある。

ライセンス料を支払うようなエンタープライズ向けの開発であれば、Oracleが出しているエンタープライズ版を選択するのがよいと思うが、そうでない場合はクラウドベンダーもしくはコミュニティが長期サポートしているものを選択するのがよさそう。

[sbtのインストールページ](https://www.scala-sbt.org/1.x/docs/ja/Installing-sbt-on-Linux.html) でopenJDKかAdoptOpenJDKをお勧めしていることからビルドツールsbtを利用する場合は、AdoptOpenJDK 8を利用するのがよいと思われる。

jdk-11はScalaが対応していない。

- [JDK、Oracle JDK、OpenJDK、Java SEってなに？](https://qiita.com/nowokay/items/c1de127354cd1b0ddc5e)
- [JDKの長期商用サポート(LTS)の提供ベンダー比較（無償利用についても言及あり）](https://qiita.com/u-tanick/items/bb166929a58a4c20bb88)