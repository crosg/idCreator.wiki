# id生成器客户端使用说明   

## http接口方式     
 假设id生成器绑定的ip为：10.97.19.58  端口为8080（这两部分可以通过id生成的配置决定），那么开发者可以通过url：:http://10.97.19.58:8080/?type=1 来获取一个id。其中的type即为id的类型参数。[具体的id生成器type规则](https://github.com/crosg/idCreator/wiki/id%E7%94%9F%E6%88%90%E5%99%A8%E7%94%9F%E6%88%90%E7%9A%84id%E7%BB%93%E6%9E%84%E8%AF%B4%E6%98%8E)。
  该请求将会使用json来提供相应，比如{"error":0,"errorMessage":"success","result":6864756700000000}    
  目前推荐使用http的方式来获取id。    

## tcp 方式    
  id生成器来提供了tcp的方式来进行访问，但目前还没有单独的客户端，我们内部使用的是一个嵌入到albianj中的客户端，具体为[id生成器的tcp接口](https://github.com/crosg/Albianj2/blob/master/Albianj.UNID.Impl/src/org/albianj/unid/service/impl/AlbianRemoteUNIDService.java)