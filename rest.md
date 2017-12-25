> * 【model】建立 Models
> * 【Serialiers】依靠 Serialiers 将数据库取出的数据 Parse 为 API 的数据（可用于返回给客户端，也可用于浏览器显示）
> * 【Viewset】ViewSet 是一个 views 的集合，根据客户端的请求（GET、POST等），返回 Serialiers 处理的数据权限 Premissions 也在这一步做处理
> * 【Routers】ViewSet 可在 Routers 进行注册，注册后会显示在 Api Root 页上
> * 【urls】在 urls 里注册 ViewSet 生成的 view，指定监听的 url

## RESTful API 规范

常用的HTTP动词有下面五个（括号里是对应的SQL命令）。
> * GET（SELECT）：从服务器取出资源（一项或多项）。
> * POST（CREATE）：在服务器新建一个资源。
> * PUT（UPDATE）：在服务器更新资源（客户端提供改变后的完整资源）。
> * PATCH（UPDATE）：在服务器更新资源（客户端提供改变的属性）。
> * DELETE（DELETE）：从服务器删除资源。

还有两个不常用的HTTP动词。
> * HEAD：获取资源的元数据。
> * OPTIONS：获取信息，关于资源的哪些属性是客户端可以改变的。

下面是一些例子。

> * GET /zoos：列出所有动物园
> * POST /zoos：新建一个动物园
> * GET /zoos/ID：获取某个指定动物园的信息
> * PUT /zoos/ID：更新某个指定动物园的信息（提供该动物园的全部信息）
> * PATCH /zoos/ID：更新某个指定动物园的信息（提供该动物园的部分信息）
> * DELETE /zoos/ID：删除某个动物园
> * GET /zoos/ID/animals：列出某个指定动物园的所有动物
> * DELETE /zoos/ID/animals/ID：删除某个指定动物园的指定动物