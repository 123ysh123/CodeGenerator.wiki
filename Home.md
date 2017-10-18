### 一款dao层的代码生成器，用于生成实体类，mybatis Mapper映射文件。
### 特点
* 零侵入，和开发项目没有任何的依赖关系，启动项目输入命令即可生成
* 零更改，生成代码可直接运行,不需要再进行更改（对绝大部分数据库操作）
* 灵活方便，根据用户输入的命令生成代码，Mapper可以多次添加方法，自动添加注释，自动导包，自动import，实体类和Mapper自动映射
 ### 
**环境** Java8，依赖 mysql-connector-java
### 
**操作步骤** 连接数据库  -->  生成entity  -->  生成Mapper
### 
**简单操作**
* link database address user password 连接数据库 example: link database 127.0.0.1:3306/tset yushaohua 123456
* gen entity table 根据表生成实体类（包含所有表的字段，路径为桌面）
* gen mapper table 根据表生成Mapper（会默认生成resultMap，baseColumn，一个insert方法，一个根据id查找记录的方法，路径为桌面）
* 更多操作，请看下面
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
* insert 插入一条记录 example:insert
* insertReturnKey 插入一条记录并返回key example:inserReturnKey
* insertBatch 批量插入 example:insertBatch
* select 参数化搜索 example:select
* selectBy?.. 根据条件查询并返回实体 example:selectByName
* select?..By?.. 根据条件查询并返回对应字段 example:selectNameById name id
* selectCountBy?.. 根据条件返回记录条数 example:selectCountByName name
* update 参数化更改 example:update
* update?..By?.. 根据条件更改对应字段 example:updateNameById name id
* deleteBy?.. 根据条件删除记录 exampl:deleteById id
### 方法名称与数据库字段映射
* 方法名称严格按照驼峰命名解析,方法名后面应紧跟对应表里的字段（不区分大小写） 
* selectByNameId name id （Name对应name Id对应id）方法将会被解析成 `Entity selectByNameId（name,id）`
* selectNameByIdlist name id(参数以list结尾表示该参数是集合) 方法将会被解析成 `List<String> selectNameByIdlist(List<Integer> idlist)`
