### 一款dao层的代码生成器，用于生成实体类，mybatis Mapper映射文件。
### 特点
* 零侵入，和开发项目没有任何的依赖关系，启动项目输入命令即可生成
* 零更改，生成代码可直接运行,不需要再进行更改（对大部分简单的操作）
* 灵活方便，根据用户输入的命令生成代码，Mapper可以多次添加方法，自动添加注释，自动导包，自动import，实体类和Mapper自动映射
 ### 
**环境** Java8，依赖 mysql-connector-java
### 
**操作步骤** 连接数据库  -->  生成entity  -->  生成Mapper
### 
### 命令
* link database address user password [save alias]  连接数据库[按此别名保存此连接]  
     example: link database 127.0.0.1:3306/tset yushaohua 123456 save as test
* use alias  使用此连接
* show links  展示所有保存的连接
* gen entity table [as alias] [in column...] [not in column...] [to path]  根据表生成实体(建议把path指定到项目中) 
    example: gen entity student in id name score to S:/sts-workspace/GenerateCode/src/main/java/com/ysh/gc/core"
* gen mapper table [as alias] [in method...] [to path]  根据表生成mapper(建议把path指定到项目中)
    example: gen mapper student in selectNameById name id,selectScoreById score id to S:/sts-workspace/GenerateCode/src/main/java/com/ysh/gc/core
* show methods 展示mapper支持的方法
### Mapper里支持的方法
* insert example:insert
* insertReturnKey example:inserReturnKey
* insertBatch example:insertBatch
* select example:select
* selectBy?.. example:selectByName
* select?..By?.. example:selectNameById name id
* selectCountBy?.. example:selectCountByName name
* update example:update
* update?..By?.. example:updateNameById name id
* deleteBy?.. exampl:deleteById id
