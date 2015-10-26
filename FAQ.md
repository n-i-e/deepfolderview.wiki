# FAQ
誰も質問してくれないことに勝手に答えるのをFAQと呼ぶのはよくあることだと思います。。。

## Mavenでビルドできません。
pom.xmlの項目の一部は、Maven Central Repositoryに収録されておりません。
groupIdがlocaldomainで始まるdependency項目がそれですので、これについては各自にて入手の上、ローカルリポジトリにインストールしてください。
また、[dirtreedb](https://github.com/n-i-e/dirtreedb)も必要です。これもローカルリポジトリにインストールしてください。

