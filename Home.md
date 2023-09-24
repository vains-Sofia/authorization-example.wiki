## Welcome to the authorization-example wiki!

### 项目说明

该项目集成Spring Authorization Server框架，框架基于OAuth2.1 & Openid Connect协议，实现了协议中的标准授权接口，并提供了很多扩展内容，该框架是Spring Security团队推出用来替代Spring Cloud OAuth2框架的，基于Spring全家桶的便利性，使用Spring OAuth2 Client和Spring OAuth2 Resource Server都可以很方便的集成。

本项目是一个集成示例项目，认证服务器、普通资源服务器、客户端服务器、Gateway网关对接方式都有提供示例；代码中含有大量注释，对于各项配置基本都有注释说明其作用，在进行基础集成之后也在此基础上添加了很多扩展功能，比如自定义的授权方式(grant_type)，扩展登录接口，自定义access token包含内容与对应的解析，授权码模式下前后端分离的登录页面支持等; 认证服务也添加了一些三方OAuth2集成的方式。

本人在学习该框架后就想着将学到的东西记录下来，于是就出了一个入门的系列，最初的只是打算写一点基础的东西，后来在读者的推动下内容越来越多，模块也越来越多，大家可以先把项目跑起来在添加别的扩展或者修改。
