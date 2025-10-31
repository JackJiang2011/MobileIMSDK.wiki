# 1、基本介绍

RainbowChat-Web是一套基于MobileIMSDK-Web的网页端IM系统。RainbowChat-Web同时也是移动端IM应用[RainbowChat](http://www.52im.net/thread-19-1-1.html)的姊妹产品。

🔥 [详细介绍](http://www.52im.net/thread-4822-1-1.html)・[运行截图](http://www.52im.net/thread-2470-1-1.html)・[运行视频](http://www.52im.net/thread-2491-1-1.html) 🔥

![输入图片说明](https://foruda.gitee.com/images/1761925744972954113/cc9c9f21_15683.png "rbpw_tb_main1.png")

![输入图片说明](https://foruda.gitee.com/images/1755516019467402847/b198af35_15683.jpeg "1.jpg")

![输入图片说明](https://foruda.gitee.com/images/1755516031046059079/1a3f9b29_15683.jpeg "2.jpg")

# 2、品质说明

 **❶ 源自真正运营的商业产品：** RainbowChat-Web的技术源于真实运营的商业产品。

 **❷ 它不是个Demo：** 不同于市面上某些开源或淘宝售卖的demo级代码，RainbowChat-Web的产品级代码演化自真正运营过的商业产品，其所依赖的通信层核心SDK（即MobileIMSDK-Web）已在数年内经过大量客户及其辐射的最终用户的使用和验证。

 **❸ 简洁、精炼、优化、原生：** RainbowChat-Web为了尽可能降低2次开发时的上手门槛、兼容性、可读性、可维护性的难度，坚持不依赖任何前端框架（这些框架通常是指AngularJS、VUE、EmberJS、React等），返璞归真，只使用原生JS+HTML+CSS（再无其它复杂性），极大降低开发者的上手难度、兼容成本，达到最简洁、最精炼、最灵活的目标（简洁、简单、回归本质的东西，才能拥最强的生命力）。

👉️ **截止目前：** RainbowChat-Web努力保证在各主流系统、主流浏览器、不同分辨率屏幕上的体验，包括但不限于：Chrome、Safari、FireFox、Edge、360浏览器、世界之窗浏览器等 ▼
![输入图片说明](https://foruda.gitee.com/images/1755516128258037692/ff6beed8_15683.jpeg "3.jpg")

# 3、运行演示

❶ [RainbowChat-Web前端功能截图](http://www.52im.net/thread-2470-1-1.html)
❷ [RainbowChat-Web运行演示视频](http://www.52im.net/thread-2491-1-1.html)

# 4、功能简介

- ✅ 支持文本消息、查看语音留言消息(由App产品发送)、图片消息、大文件消息、查看短视频消息(由App产品发送)、名片消息、位置消息、消息表情、快捷消息、消息撤回、消息转发等；
- ✅ 支持一对一陌生人聊天模式；
- ✅ 支持一对一正式好友聊天模式；
- ✅ 支持多对多群聊聊天模式；
- ✅ 完善的群组信息管理：建群、退群、解散、转让、邀请、踢人、群公告等；
- ✅ 完整的注册、登陆、密码找回等等功能闭环；
- ✅ 个人中心功能：改基本信息、改个性签名、改头像、改密码等；
- ✅ 支持查看个人相册、个人语音介绍；
- ✅ 完整的离线消息/指令拉取机制；
- ✅ 完整的历史消息/指令存取机制；
- ✅ 完整的好友关系管理：查找好友、发出请求、处理请求、删除好友、好友备注等；
- ✅ 以及其它未提及的功能和特性。

# 5、技术亮点 

- ⭐️  **轻量易使用** ：纯原生JS编写，坚持不依赖任何前端框架（这些框架通常是指AngularJS、VUE、EmberJS、React等）；
- ⭐️  **模块化设计** ：所有UI模块、数据逻辑均由独立封装的JS对象管理，代码规范、低耦合，有效防止代码复杂性扩散；
- ⭐️  **浏览器跨域** ：所有AJAX接口均为JSONP实现，百分百支持跨域；
- ⭐️  **通信代码解偶** ：得益于高内聚的[MobileIMSDK-Web](http://www.52im.net/thread-959-1-1.html)工程，实现了IM功能逻辑与网络通信的解偶，利于持续升级、重用和维护（这是经验不足的IM产品做不到的）；
- ⭐️  **支持WebSocket** ：并非某些产品中还在使用的过时“长轮询”技术，真正的“即时通讯”；
- ⭐️  **网络兼容性好** ：核心层基于MobileIMSDK-Web技术，在不支持WebSocket的情况下仍可很好地工作；
- ⭐️  **断网恢复能力** ：拥有网络状况自动检测、断网自动治愈的能力；
- ⭐️  **轻松支持加密** ：一个参数即可开启SSL/TLS通信加密；
- ⭐️  **服务端慢io解偶** ：IM实例本身坚持不直接进行DB等慢io的读、写，保证IM实时消息高吞吐和性能；
- ⭐️  **服务端逻辑解偶** ：得益于MobileIMSDK-Web工程，实现了上层逻辑与网络通信核心的解偶，底层数据通信全部通过低偶合的回调通知来实现；
- ⭐️  **完善的log记录** ：服务端使用log4js日志框架，确保每一关键步骤都有日志输出，让您的运行调试更为便利；
- ⭐️  **聊天协议兼容** ：实现了与[RainbowChat-APP](http://www.52im.net/thread-19-1-1.html)产品完全兼容的协议模型；
- ⭐️  **消息收发互通** ：实现了与RainbowChat-APP产品的无缝消息互通。

# 6、当前支持的聊天消息类型
![输入图片说明](https://foruda.gitee.com/images/1755517054092531293/b84a74d9_15683.jpeg "4_all_funcs.jpg")

# 7、登陆、注册、忘记密码等功能截图
![输入图片说明](https://foruda.gitee.com/images/1755517079564356443/e926e90f_15683.jpeg "5_login.jpg")

# 8、“我”的个人中心等功能截图
![输入图片说明](https://foruda.gitee.com/images/1755517095124927926/50ebc77b_15683.jpeg "6_profile.jpg")

# 9、“设置”等辅助功能截图
![输入图片说明](https://foruda.gitee.com/images/1755517108621370615/d19c7a55_15683.jpeg "7_setups.jpg")

# 10、添加好友（发出申请）
![输入图片说明](https://foruda.gitee.com/images/1755517122581044882/630f9cc1_15683.jpeg "8_friend_req.jpg")

# 11、处理好友请求、删除好友等截图
![输入图片说明](https://foruda.gitee.com/images/1755517135824223546/3349f413_15683.jpeg "9_process_req.jpg")

# 12、一对一陌生人聊天
![输入图片说明](https://foruda.gitee.com/images/1755517151909421072/aaf91529_15683.jpeg "10_guest_chat.jpg")

# 13、一对一好友聊天
![输入图片说明](https://foruda.gitee.com/images/1755517167057817225/bf3f9920_15683.jpeg "11_friend_chat.jpg")

# 14、创建群聊功能
![输入图片说明](https://foruda.gitee.com/images/1755517183293208373/b8ff6528_15683.jpeg "12_create_group.jpg")

# 15、群聊聊天界面
![输入图片说明](https://foruda.gitee.com/images/1755517202250953101/614afc26_15683.jpeg "13_group_chat.jpg")

# 16、群信息管理（用于群主）
![输入图片说明](https://foruda.gitee.com/images/1755517219615395777/f1d84b01_15683.jpeg "14_group_mrg_owner.jpg")

# 17、群信息管理（普通群员）
![输入图片说明](https://foruda.gitee.com/images/1755517236591947214/1c965c7f_15683.jpeg "15_group_mrg_member.jpg")

# 18、发送“个人名片”消息
![输入图片说明](https://foruda.gitee.com/images/1755517281373685782/98b0883f_15683.jpeg "16_user_contact.jpg")

# 19、发送“群名片”消息
![输入图片说明](https://foruda.gitee.com/images/1755517296554550081/5dd8cd58_15683.jpeg "17_group_contact.jpg")

# 20、发送“位置”消息
![输入图片说明](https://foruda.gitee.com/images/1755517313586645272/9a8b82a0_15683.jpeg "18_location.jpg")

# 21、“消息撤回”功能
![输入图片说明](https://foruda.gitee.com/images/1755517327968464821/ee3e7778_15683.jpeg "19_revoke.jpg")

# 22、“消息转发”功能
![输入图片说明](https://foruda.gitee.com/images/1755517342372475284/7f53f6f4_15683.jpeg "20_forward.jpg")

# 23、“消息引用”功能
![输入图片说明](https://foruda.gitee.com/images/1755517358154488041/24a28a00_15683.jpeg "21_quote.jpg")

# 24、“@”功能
![输入图片说明](https://foruda.gitee.com/images/1755517392218221598/2682ceda_15683.jpeg "22_at.jpg")

# 25、其它特性和细节

 **聊天区上方聊天对象信息显示：** （[查看演示视频](https://www.bilibili.com/video/BV1Dg4y1K727/)）
![输入图片说明](https://foruda.gitee.com/images/1755517409603774122/45c40a39_15683.jpeg "23_new.jpg")

 **消息送达状态图标显示：** （[查看视频](https://www.bilibili.com/video/BV1DP411q71L/)）
![输入图片说明](https://foruda.gitee.com/images/1755517426278730757/7867525e_15683.jpeg "24_qos.jpg")


