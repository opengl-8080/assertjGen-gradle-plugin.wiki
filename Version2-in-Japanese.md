ここでは、 assertjGen-gradle-plugin の version2 についての説明を記載します。  
version1 については [Version1 in Japanese](Version1-in-Japanese) を参照してください。

# Version1 との違い
Version1 は、 [AssertJ Assertions Generator](https://github.com/joel-costigliola/assertj-assertions-generator) が提供している CLI 用の API をラップしただけのシンプルなプラグインでした。  
CLI の API は AssertJ Assertions Generator の最小限の機能しか提供していなかったため、 Version1 がサポートする機能も限られていました。

一方で、 Version2 は[AssertJ Assertions Generator Maven Plugin](https://github.com/joel-costigliola/assertj-assertions-generator-maven-plugin) を完全にラップしています。  
従って、 Version2 は Maven Plugin と同等の機能を提供することができます。

# 使い方
## インストール方法
[Gradle - Plugin: com.github.opengl-BOBO.assertjGen](https://plugins.gradle.org/plugin/com.github.opengl-BOBO.assertjGen)

このページに設定方法が載っているので、そちらを参照ください。

## これはなに？
`assertjGen` タスクを追加するプラグインです。

このタスクは、 [AssertJ Assertions Generator](http://joel-costigliola.github.io/assertj/assertj-assertions-generator.html) を使用してアサーションクラスを生成します。

アサーションクラスが何なのかについては、リンク先を参照していただくか、 [こちらの Qiita の記事](http://qiita.com/opengl-8080/items/b07307ab0d33422be9c5#%E6%A4%9C%E8%A8%BC%E7%94%A8%E3%82%AF%E3%83%A9%E3%82%B9%E3%82%92%E8%87%AA%E5%8B%95%E7%94%9F%E6%88%90%E3%81%99%E3%82%8B) を参照してください。

## 設定
### 基本
**build.gradle**

```groovy
buildscript {
    repositories {
        maven {
          url "https://plugins.gradle.org/m2/"
        }
    }
    dependencies {
        classpath "gradle.plugin.com.github.opengl-8080:assertjGen-gradle-plugin:2.0.0"
    }
}

apply plugin: "com.github.opengl-BOBO.assertjGen"

repositories {
    mavenCentral()
}

dependencies {
    testCompile 'junit:junit:4.12'
    testCompile 'org.assertj:assertj-core:3.5.2'
}

assertjGen {
    packages = ['foo.bar']
}
```

プラグインを読み込んで、 `assertjGen` を使って各種オプションを指定していきます。

### Maven プラグインが提供しているオプション
Version2 は Maven プラグインをそのままラップしているので、オプションの指定の仕方などは基本的にどれも Maven プラグインと同じです。  
Maven プラグインとの大きな違いは、記法が Gradle (Groovy) の方法に則っているという点です。

```groovy
assertjGen {
    /*
     * Assertion を作成するクラスが存在するパッケージを List で指定する.
     * これか classes のいずれかは、必ず指定しなければならない.
     */
    packages = ['foo.bar', 'fizz.buzz']

    /*
     * Assertion を作成するクラスを List で指定する.
     * これか packages のいずれかは、必ず指定しなければならない.
     */
    classes = ['foo.bar.SomeClass', 'fizz.buzz.AnyClass']
}
```




### Gradle プラグインが追加で提供しているオプション
#### configuration を追加する
#### sourceSets を追加する
### IDE で使用する

# リリースノート


