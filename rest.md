> * 【model】建立 Models
> * 【Serialiers】依靠 Serialiers 将数据库取出的数据 Parse 为 API 的数据（可用于返回给客户端，也可用于浏览器显示）
> * 【Viewset】ViewSet 是一个 views 的集合，根据客户端的请求（GET、POST等），返回 Serialiers 处理的数据权限 Premissions 也在这一步做处理
> * 【Routers】ViewSet 可在 Routers 进行注册，注册后会显示在 Api Root 页上
> * 【urls】在 urls 里注册 ViewSet 生成的 view，指定监听的 url