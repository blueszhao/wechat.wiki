## 跟帖加入repo

[跟帖加入repo](#1)

## 事关微信分享接口关闭

2014/12/31 微信关闭了未公开的js分享接口，导致新版本微信6.0.2下，微信的分享及回调处理失效，包括：
- 设置分享标题：目前只能通过document.title来设置（方法见下文）
- 设置描述信息：不再支持
- 设置分享缩略图：通过隐藏图片的方式可以设置（方法见下文）
- 设置分享网址：无法直接设置
- 消息转发网页出现网址信息
- 不支持分享后的回调处理

### 目前最新动态

- [zxlie/WeixinAPI](https://github.com/zxlie/WeixinApi) 提供了升级版本，采用hack方法，实现了安卓上已有的分享功能；ios上还没应对方案
- [zxlie的博文:受影响的WeixinApi用户请更新](http://www.baidufe.com/item/6d0ca3449bfdb612f3ac.html)
- [讨论贴(V2EX):微信 WeixinApi 失效...有什么地方可以反映问题？](http://hk.v2ex.com/t/158996#reply0)
- [讨论贴(WeixinAPI):zxlie/WeixinAPI#40](/zxlie/WeixinApi/issues/40)
- 据各种非官方渠道信息透露，近期微信会针公众号开放js分享调用接口
 ![](http://sh.yun.ftn.qq.com/ftn_handler/1af13531855bc51d5592da5918c813d69e85f0da8b230f312ab7d17fe8fdd1e0/?fname=093CA0585347C75B49190B5104DB5456.png&cn=0&cv=30111&size=640*640)

### 解决微信分享缩略图问题

在body开始时，隐藏一个 300X300的图片，微信会首选这个图片作为分享缩略图

![](http://sh.yun.ftn.qq.com/ftn_handler/4ff8b0ccbb17252211290e09ec78123759e15ce68d00c8fb10b13f15073ace6d/?fname=QQ20150104-3.png&cn=0&cv=30111&size=640*640)

### 如何解决分享文字信息的问题

直接修改head的title信息

    document.title = '分享信息文本'


## 和微信不得不说的事

### 微信里网页被封禁，怎么办？

可以申诉处理

2014年9月公司官网在微信里被封，打开时提示被举报。我是通过微信官方网站申诉的，具体哪个口子不记得了，就是微信官网上找了一个联系入口。。。反正 什么公司业务介绍、网站介绍。。。公司备案信息之类的，写了一堆。大概两个小时后就解封了。

### 微信公众号可信网址

微信公众平台有一个“可信网址”白名单，它是由微信团队负责管理的。如果微信公众账号使用的网址在“可信网址”白名单之列，用户填写表单时就不会弹出防欺诈警告。

内容来自：[微信网](http://www.wechatnet.com/article/kaifajishu/2014-04-03/14691.html) 

有这样尝试过的同学说一声啊。