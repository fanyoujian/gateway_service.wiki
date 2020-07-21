打包 生成 jar : 简单的案例 如下：

1  选择 Project Structure => Artiifcts => JAR => From modules with ... E:\gateWaySpcace\gtauth 

   选择 build  artifcts 


   备注： 选择 copy to the out directory and link via manifest

2 java -Dfile.encoding=UTF-8 -jar D:\serverregsiter\out\artifacts\serverregsiter_jar\serverregsiter.jar 

  或者进入 .jar 路径下面 执行 java -Dfile.encoding=UTF-8 -jar serverregsiter.jar


 3 linux 服务器 需要将 serverregsiter_jar 下面的所有文件copy 后执行


 java -Dfile.encoding=UTF-8 -jar /e/gateWaySpcace/gtauth/out/artifacts/gtauth_jar/gtauth.jar

文件映射
docker run --name gateway9098 -v /home/zixiu/gateway9098/logs:/logs -p 9088:9088 -d gateway9098



 java -Dfile.encoding=UTF-8 -jar gtauth.jar


 java -Dfile.encoding=UTF-8 -jar D:\gateWaySpcace\gtauth\out\artifacts\gtauth_jar\gtauth.jar



 java -Dfile.encoding=UTF-8 -jar 