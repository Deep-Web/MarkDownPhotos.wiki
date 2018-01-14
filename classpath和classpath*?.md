classpath 和 classpath* 区别： 

<param-value>classpath:applicationContext.xml</param-value>  
classpath：只会到你的class路径中查找找文件; 就是你的Java类放置的地方，应该就是项目中的Java Resource


classpath*：不仅包含class路径，还包括jar文件中(class路径)进行查找. 
classpath*的使用：当项目中有多个classpath路径，并同时加载多个classpath路径下（此种情况多数不会遇到）的文件，*就发挥了作用，如果不加*，则表示仅仅加载第一个classpath路径，代码片段： 
Java代码  收藏代码
<param-value>classpath*:context/conf/controller*.xml</param-value> 