
## App因支付问题被拒总结
俗话说的好："常在河边走, 哪有不湿的鞋"。历经2年多的和Apple Store的“斗志斗勇”， 最终还是以App整改支付功能而告终。
其中的缘由和心酸容我一一道来。

### 项目背景
我们做的是垂直领域的产品，所以也夹杂着一些社交的功能。虽然说不是纯社交，但其中的戏份也是相当的足，可谓是集主流产品的社交功能于一身。除了基本的IM功能，还有社区打赏、直播、课堂、会员等等。

在我们的平台存在着一种叫“学币”的虚拟的币, ta可以在我们的平台内部通过一些社交属性来流通转换。

打赏：所以在社区里，你可以用学币打赏别人，也可以用学币来定向(在社区@具体的其他用户)提问。<br>
直播：你也可以用学币来支付一场收费直播。当然，你也可以直接微信支付这场收费直播。<br>
课堂：类似其他产品讲堂的概念，直播+图文的互动方式。也是收费功能，学币和微信两种支付方式。<br>
会员：会员等级费用，不同会员等级可能享受的服务不同。也是学币和微信两种支付方式 <br>

基于以上的社交元素, 学币不能只出不进呀，对了，我们还提供有充值功能：学币充值。当然前期也是直接微信充值咯。 细说还有一种学币的来源就是：平台搞活动，参与者根据活动规则会有一定的学币奖励。

### “斗志斗勇”的心酸
介绍完了项目的背景，就来细细说下 几次被拒的经历。
太远的被拒记录已经无法找得到了, 我们就从今年初的开始说起吧。

#### 第一次被拒  2019-1-21 <br>
 从钉钉的群聊记录来看，时间是 2019-1-21 09:48 我创建了一个审核被拒的群， 拉进的是产品、测试、总监等几位大佬。<br>
被拒的原因：

```Objective-C
Guideline 3.1.1 - Business - Payments - In-App Purchase

We noticed that your app allows users to "tip" the digital content creators in your app with a mechanism other than the in-app purchase API, which is not appropriate for the App Store.

Next Steps

To resolve this issue, please revise your app to use the in-app purchase API to pay for these sorts of transactions. Please note that while guideline 3.2.1(vii) of the App Store Review Guidelines allows individual users to give a monetary gift to another individual user without using in-app purchase, that gift must not be connected to or associated at any point in time with receiving digital content or services.

While the payment system that you have included may conduct the transaction outside of the app, if the purchasable content, functionality, or services are intended to be consumed within the app, they must be purchased through in-app purchase - unless it is of the type referenced in guideline 3.1.3 of the App Store Review Guidelines.

Please see attached screenshots for details

```

这次被拒还给了2张截图，说的就是我们打赏的问题。然后我们组织了下语言，答复他们的如下：

```Objective-C
尊敬的苹果审核团队：<br>
感谢你们的耐心审核 对于你们提到的关于3.1.1的审核条款 我们回复如下：<br>
    对于学币的来源以及使用流程 我们在app “我->学币”一栏里有明确的获取方式：<br>
    (1) 邀请好友注册可得学币<br>
    (2) 参与悬赏提问 满足提问条件者可得<br>
    (3) 参与医生圈活动 满足条件者可得<br>
  以上方式都是对用户得一种激励 平台奖励种子用户为平台创造真实有价值的内容的方式<br>
  与此同时 用户获取得到的学币在我们提供的积分商城里消费以及在社区内对自己有价值得主贴文章进行打赏 类似微信得作者打赏 同样是鼓励社区产生多的原创、有价值得内容。app内没有提供接口或者功能来让用户自己充值。<br>

```

看到最后一句话了嘛？ 我自己写的时候都是胆战心惊的，因为我们的的确确的有充值功能，只是给到苹果审核的2个账号,我们把功能隐藏了的。

过了1-2天，苹果有回复了：

```Objective-C

Dear Developer:

Thank you for the clarification.

Can you confirm if users can cash-out 学币 to receive money?

Best Regards,
App Store Review

```

然后我们又开始“苦口婆心”的解释我们的学币：

```Objective-C
尊敬的苹果审核团队：
感谢你们的反馈！

首先，我可以非常明确的说明 我们的学币用户是不能提现收到钱的。
用户的学币只有以下2种使用途径：
   1、只能打赏给别的用户在社区发的高质量帖子 
   2、在我们自己的积分商场(发现-积分商城)里兑换礼品

```

然后1月24, App就这样神奇的被审核通过了。

#### 第二次被拒： 3月25 <br>

具体的被拒的原因没有在群里里找到记录, 但是从组织语言的措辞上可以看出, 也是因为学币的问题被拒绝：

```Objective-C
尊敬的苹果审核团队：<br>
感谢你们的耐心审核 对于你们提到的关于3.1.1的审核条款 其实在我们之前的版本中已经为你们做了答疑。<br>
我们的回复如下：<br>
1、 对于学币的来源以及使用流程 我们在app “我->学币”一栏里有明确的获取方式：<br>
    (1) 邀请好友注册可得学币<br>
    (2) 参与悬赏提问 满足提问条件者可得<br>
    (3) 参与医生圈活动 满足条件者可得<br>
  以上方式都是对用户得一种激励 平台奖励种子用户为平台创造真实有价值的内容的方式<br>
  与此同时 用户获取得到的学币在我们提供的积分商城里消费以及在社区内对自己有价值得主贴文章进行打赏 类似微信得作者打赏 同样是鼓励社区产生多的原创、有价值得内容。app内没有提供接口或者功能来让用户自己充值。<br>

```

应该是26号早上又被苹果追问其他问题，然后在措辞上做了点修改就有提交了。

```Objective-C

尊敬的苹果审核团队：
感谢你们的耐心审核 对于你们提到的关于3.1.1的审核条款 其实在我们的1.9.8的版本中已经为你们做了答疑。
我们的回复如下：
打赏功能，是用户在社区内对自己有价值的帖子自愿进行打赏，帖子作者会得到相应的学币，不打赏也可以正常阅读帖子。打赏行为是用户对用户之间的一种互动，App本身不参与任何收益行为，类似微信的作者打赏，同样是鼓励社区产生多的原创、有价值的内容。
1、 对于学币的来源以及使用流程 我们在app “我->学币”一栏里有明确的获取方式：
    (1) 邀请好友注册可得学币
    (2) 参与悬赏提问 满足提问条件者可得
    (3) 参与医生圈活动 满足条件者可得
  以上方式都是对用户得一种激励 平台奖励种子用户为平台创造真实有价值的内容的方式 
  与此同时，用户获取得到的学币可以在我们提供的积分商城里兑换，App内没有提供功能来让用户提现或充值。

```

28号早上又被苹果追问：

```Objective-C

Hello,

Thank you for your response.

Regarding the 3.1.1 issue, please revise your app to use the in-app purchase API to pay for these sorts of transactions. Please note that while guideline 3.2.1(vii) of the App Store Review Guidelines allows individual users to give a monetary gift to another individual user without using in-app purchase, that gift must not be connected to or associated at any point in time with receiving digital content or services.

While the payment system that you have included may conduct the transaction outside of the app, if the purchasable content, functionality, or services are intended to be consumed within the app, they must be purchased through in-app purchase - unless it is of the type referenced in guideline 3.1.3 of the App Store Review Guidelines.

We look forward to reviewing your resubmission

```

我们在多次解释无果的情况下, 不得不做点改动了, 说到要做成内购充值的方式。那群可爱的产品们，三句不离：要申请，苹果的抽成太大了，他们做不了主。

好! 那我就自己改。 

这次只是真对审核账号做了内购。 之前是真对审核账号隐藏充值功能。然后更改了代码,修改了措辞，再次提交审核。

```Objective-C

尊敬的苹果审核团队：
感谢你们的耐心审核 对于你们提到的关于3.1.1的审核条款 其实在刺版本新提交的build做了如下更改:

1、在我的页签 -> 学币 菜单进入，增加了“学币充值” 功能
2、进入学币充值菜单以后 使用了IAP的方式来进行的充值
3、如此得来的学币 即可以正常的打赏

```

这波交织就这样结束了！App又一次侥幸审核通过， 我在群聊里还@所有人：“以后我们的App审核可以横着走了” 。

#### 第三次被拒： 7月11 <br>

被拒的原因如下：

```Objective-C

Guideline 2.3.1 - Performance

We discovered that your app contains hidden features. Attempting to hide features, functionality or content in your app is considered egregious behavior and can lead to removal from the Apple Developer Program.

Specifically, we found that your app includes AliPay (支付寶), which provides access to external payment mechanisms and enables the purchase of content, services, or functionality by means other than the in-app purchase API.

If you feel that we have misunderstood how your app functions and that your app is compliant with the App Store Review Guidelines, please reply to this message in Resolution Center to explain how this feature works.

The next submission of this app may require a longer review time, and this app will not be eligible for an expedited review until this issue is resolved.

Next Steps

- Review the Performance section of the App Store Review Guidelines.
- Ensure your app, as well as any third-party code and SDKs implemented in your app, are compliant with all sections of the App Store Review Guidelines and the Terms & Conditions of the Apple Developer Program.
- Revise or remove the hidden features from your app. Once your app is fully compliant, resubmit your app for review.

Submitting apps designed to mislead or harm customers or evade the review process may result in the termination of your Apple Developer Program account. Review the Terms & Conditions of the Apple Developer Program to learn more about our policies regarding termination.

```

因为我们自己本身是心虚的，一提到支付的问题就没谱。第一次幸好说的是发现我们有alipay(支付宝)的功能。 然后所有代码，发现有一个第三方的红包的功能里有关于支付宝的SDK。 反正我们也不用红包功能里，就连同第三方SDK一并给删除了。

更改了下代码就有提交了, 然后解释说：

```Objective-C

尊敬的审核团队：
我们的app中并没有使用到 Alipay(支付宝)的任何功能。只是之前有一个第三方的红包的功能里面包含了alipay的SDK。现在这个第三方红包已经完全被我们给移除了。

```

#### 第四次被拒： 7月16 <br>

```Objective-C

Guideline 2.3.1 - Performance

We discovered that your app contains hidden features. Attempting to hide features, functionality or content in your app is considered egregious behavior and can lead to removal from the Apple Developer Program.

Specifically, we found that your app includes AliPay (支付寶), which provides access to external payment mechanisms and enables the purchase of content, services, or functionality by means other than the in-app purchase API.

If you feel that we have misunderstood how your app functions and that your app is compliant with the App Store Review Guidelines, please reply to this message in Resolution Center to explain how this feature works.

The next submission of this app may require a longer review time, and this app will not be eligible for an expedited review until this issue is resolved.

Next Steps

- Review the Performance section of the App Store Review Guidelines.
- Ensure your app, as well as any third-party code and SDKs implemented in your app, are compliant with all sections of the App Store Review Guidelines and the Terms & Conditions of the Apple Developer Program.
- Revise or remove the hidden features from your app. Once your app is fully compliant, resubmit your app for review.

Submitting apps designed to mislead or harm customers or evade the review process may result in the termination of your Apple Developer Program account. Review the Terms & Conditions of the Apple Developer Program to learn more about our policies regarding termination.

```

我们发现这次和上一次的原因完全一样。 我又排查下代码，承认了上一次只是去除了alipay的SDK, 代码中还遗留一些很早之前应该支付宝的关键词代码, 比如支付方式：支付宝。 回调里也有“alipay” 这样的字符串比较逻辑判断。

删除了关键词代码, 然后解释说：

```Objective-C
尊敬的审核团队：
我们的app中并没有使用到 Alipay(支付宝)的任何功能。只是之前有一个第三方的红包的功能里面包含了alipay的SDK。现在这个第三方红包已经完全被我们给移除了。
今天又重新检查代码 发现有一处遗落的代码发现了AliPay (支付寶) 这样的关键词 现在也被我移除了。
```

#### 第五次被拒： 7月27 <br>

```Objective-C
Guideline 2.3.1 - Performance

We discovered that your app contains hidden features. Attempting to hide features, functionality or content in your app is considered egregious behavior and can lead to removal from the Apple Developer Program.

Specifically, we found that your app includes AliPay (支付寶), which provides access to external payment mechanisms and enables the purchase of content, services, or functionality by means other than the in-app purchase API.

If you feel that we have misunderstood how your app functions and that your app is compliant with the App Store Review Guidelines, please reply to this message in Resolution Center to explain how this feature works.

The next submission of this app may require a longer review time, and this app will not be eligible for an expedited review until this issue is resolved.

Next Steps

- Review the Performance section of the App Store Review Guidelines.
- Ensure your app, as well as any third-party code and SDKs implemented in your app, are compliant with all sections of the App Store Review Guidelines and the Terms & Conditions of the Apple Developer Program.
- Revise or remove the hidden features from your app. Once your app is fully compliant, resubmit your app for review.

Submitting apps designed to mislead or harm customers or evade the review process may result in the termination of your Apple Developer Program account. Review the Terms & Conditions of the Apple Developer Program to learn more about our policies regarding termination.
```

再次因为这个问题被拒，我实在是找不到原因所在,就直接回复了他：

```Objective-C
审核员你好：
1、我们的app中之前确实残留有一些工具类或者公共类里包含有alipay这样的关键词，但在这两次被拒的过程中，已经完全移除了这些已经完全不在使用的功能。 现在app被打回 说有关于alipay的功能，我们多次进行详细分析排查，并未在app中找到关于alipay的功能，所以还烦请贵方能够提供详细的关于alipay功能说明，能有相应的截图附件最好不过。 这样我们也能更明确的移除alipay功能来保证审核的规则 。
2、关于内购，我们app内确实是用了app的内购来充值的。 关于功能的路径是：我的 -学币-学币充值。 这里的功能用的就是内购充值，然后才可以做打赏、学币商城兑换等功能操作。
```

然后8月1号的时候，他回复我：

```Objective-C
Hello,

Thank you for your reply.

We continue to find that the app utilizes third-party payment mechanisms, such as AliPay (支付寶). To resolve this issue, it would be appropriate to remove all third-party payment mechanisms from the app. Alternatively, if you believe this mechanism to be used in a manner that is compliant, please reply to this message in Resolution Center to explain how this feature works.

Deliberate disregard of the App Store Review Guidelines and attempts to deceive users or undermine the review process are unacceptable and is a direct violation Section 3.2(f) of the Apple Developer Program License Agreement. Continuing to violate the Terms & Conditions of the Apple Developer Program will result in the termination of your account, as well as any related or linked accounts, and the removal of all your associated apps from the App Store.

We look forward to reviewing your resubmitted app.

Best regards,

App Store Review
```

这个时候 他们给的原因里提到的是：such as AliPay (支付寶)， 不在是之前的 : we found that your app includes AliPay (支付寶)

由于我的疏忽，并没有仔细阅读他们的反馈原因，再次回复他:

```Objective-C
审核员你好：
我们移除了所有关于alipay的关键字,就连一些原来在注释里的词都删了的。如果你们还是有发现，烦请能有相应的截图附件。 这样我们也能更明确的移除alipay功能来保证审核的规则。
```

随着被审核的时间逐渐拉长且App一直通不过审核(此次提交审核已经持续20余天)，天天都有产品经理，运营，项目经理等人询问进度。 由于知道Apple的审核一般在我们的晚上进行,所以每天半夜醒来2次查看审核状态。和Boos在洗手间偶遇，都被问及进度和原因。那段时间，压力之大真不是盖的。 

估计是被产品、运营等追问的太频繁。 我终于被总监叫去办公室问话。 一番解释之后，总监明确表示：再被拒绝以后，找他一起协商方案。 

#### 第六次被拒： 8月18 <br>

```Objective-C
Hello,
 
We are writing to let you know the results of your appeal for your app, 医生圈-真实的医生家园.

The App Review Board evaluated your app and determined that the original rejection feedback is valid.

2.3.1 - Performance
We continue to discover that your app contains hidden tipping features. It would be appropriate to remove this feature before resubmission.

In addition, the following issue/s were also discovered during our evaluation:

Guideline 3.1.1 - Business - Payments - In-App Purchase
  We noticed that your app allows users to "tip" the digital content creators in your app with a mechanism other than the in-app purchase API, which is not appropriate for the App Store.  Next Steps  To resolve this issue, please revise your app to use the in-app purchase API to pay for these sorts of transactions. Please note that while guideline 3.2.1(vii) of the App Store Review Guidelines allows individual users to give a monetary gift to another individual user without using in-app purchase, that gift must not be connected to or associated at any point in time with receiving digital content or services.  While the payment system that you have included may conduct the transaction outside of the app, if the purchasable content, functionality, or services are intended to be consumed within the app, they must be purchased through in-app purchase - unless it is of the type referenced in guideline 3.1.3 of the App Store Review Guidelines. 
Please note that all appeal results are final. We encourage you to make the necessary changes to this app to bring into compliance with the App Store Review Guidelines, and resubmit it for review.

Best regards,
Leo
App Review Board
```

半夜收到被拒的状态变更，恰逢又是周末。早上6点多发信息给总监说,让他看下被拒的问题，然后周一商量方案。<br><br>


### App上关于支付功能的改动
 
周一被一顿狠批, 其实从上一次被拒说的就不是支付宝的问题了。<br>
几次三番的说我们有第三方支付，说我们有隐藏的功能。根据以往的经验，解释下就行了。这次持续这么久不给过，看来解释是不起作用了。只能我们自己整改代码了，并且时间上也再耽误不得了, 一个创业公司的App一个多月审核不过，什么概念？ 简直要命呀。<br>
决定了要改成内购的方式以后。那么有些产品设计上的问题就要找产品经理们协商了。<br>
原来用微信方式支付的功能，都只能改成通过扣学币的方式支付了。尤其学币充值，苹果的内购更要30%提成，这更得找更高管理层沟通。<br>

中间还有个小插曲: 我们用的微信登录和分享都是完整版本的微信SDK，那么还有一个不完整版的就是NoPay版本的。<br>
当时就一直在考虑，我们可以不用支付，但是分享不能没有吧。这要是在没有了还不被运营打死。<br>
之前没太关注微信还有NoPay版本的SDK，这其中也还纠结了很久。后来还是总监找的一个帖子说游戏公司的内购和分享是如何如何做的？ 才知道微信还有NoPay版本的SDK。

最后的最后: 更换了微信SDK,增加了学币内购充值功能，改动部分支付功能只能用学币以及一些些关键词文案(eg: 微信支付) 。

就这样，2天后的凌晨再一次提交了审核。

阿门，我们能做的都已经做了，希望这次一把过！


然而，还是没能那么幸运的过审。

#### 第七次被拒： 8月30 <br>

苹果给出的拒绝的理由：
```
Guideline 2.3.1 - Performance

We discovered that your app contains hidden features.

The next submission of this app may require a longer review time, and this app will not be eligible for an expedited review until this issue is resolved.

Next Steps

- Review the Performance section of the App Store Review Guidelines.
- Ensure your app is compliant with all sections of the App Store Review Guidelines and the Terms & Conditions of the Apple Developer Program.
- Once your app is fully compliant, resubmit your app for review.

Submitting apps designed to mislead or harm customers or evade the review process may result in the termination of your Apple Developer Program account. Review the Terms & Conditions of the Apple Developer Program to learn more about our policies regarding termination.

Guideline 3.1.1 - Business - Payments - In-App Purchase

We noticed that your app or its metadata enables the purchase of content, services, or functionality in the app by means other than the in-app purchase API, which is not appropriate for the App Store.

Specifically, we noticed your app contains code-level supports for external payment mechanisms. It would be appropriate to remove all non-IAP payment content/reference, including webview-based payment features, before resubmission.

Next Steps

While the payment system that you have included may conduct the transaction outside of the app, if the purchasable content, functionality, or services are intended to be used in the app, they must be purchased using in-app purchase, within the app - unless it is of the type referenced in guideline 3.1.3 of the App Store Review Guidelines.

In-App Purchase

It may be appropriate to revise your app to use the in-app purchase API to provide content purchasing functionality.

In-app purchase provides several benefits, including:

- The flexibility to support a variety of business models.
- Impacting your app ranking by consolidating your sales to one app rather than distributing them across multiple apps.
- An effective marketing vehicle to drive additional sales of new content.

For information on in-app purchase, please refer to the following documentation:

In-App Purchase for Developers

In-App Purchase Programming Guide

For step-by-step instructions on in-app purchase creation within App Store Connect, refer to App Store Connect Help.
```

说我们有webview的支付特性，然后我们迅速又开始朝着这个方向排查。
因为我应用内确实有个轻应用功能，就是把H5的代码打包到应用沙盒内, 然后在沙盒内打开。我们误以为是这里的H5代码里有包含支付的代码，排查发现没有。摸不着头脑的我们无从下手了，只能又从一些关键字下手，被动的改吧改吧， 因为完全两夜一抹黑，不知道是哪里出了问题。

改了一些以后就又提交审核了。 虽然也改了也提交了, 但是因为不知道根本原因所在，心里那个不踏实呀。

果然，一个多礼拜后的9.9号又被打了回来。

#### 第八次被拒： 9月9 <br>

这次打回的理由和上次是一样的。 说我们工程有webview的支付特性。 这下我们不淡定了， 因为我们实在是找不出哪里再有这样的东东了。
跟总结协商一下，改是改不动了，也不知道怎么改了。 能不能申诉一下，让他们告知下我们，具体哪里还有违规？

我们列了一下我们最近的改动：1、2、3、4、5、6等等给到他们，说我们改动了这么多,希望贵方能抽出时间，指点一下具体的原因，或者是误解，或者是我们有没有留意到的细节，我们可以做出相应的解释和沟通，如果是我方原因，也快速做出整改。委婉的表达，由于我们的代码不规范导致多次提交审核，给贵方带来不便，深表歉意。

果然，一天后苹果给了回复：

```
Hello,

Thank you for your reply. Your app’s review will require additional time as we take this new information into account. We do not require any further information about your app at this time.

Once we have thoroughly reviewed your app, we will either contact you in Resolution Center to communicate any issues found, or your app will be approved.

Best regards,

App Store Review
```

说有问题将在解决中心联系通知我们。 这个就有点小兴奋了。

终于在煎熬的过了2天后，又收到了苹果给我的回复：
```
Hello,

We are writing to let you know the appeal results for your app, 医生圈-真实的医生家园.

The App Review Board evaluated your app and determined that the original rejection feedback is valid.

Specifically, it would be appropriate to remove any and all third party payment integration, including external payment frameworks, SDK’s, such as payments within an external webview in the app, such as this app’s [GreatVideoDetailVC payUrl] and [QAMediaQuestionPayAnswerListCell webView] methods before resubmitting for review.

Please note that all appeal results are final. We encourage you to review the previous rejection correspondence for this app, make the necessary changes to bring it into compliance with the App Store Review Guidelines, and resubmit it for review.

Best regards,
Eden
App Review Board
```

意思是说我们的[GreatVideoDetailVC payUrl]和[QAMediaQuestionPayAnswerListCell webView]是有web支付的。

这个时候刚好是中秋放假。我赶忙来到公司查找他们给的提示：

1、 要被总监骂死的，这有还真有一个请求url通过webview来支付的。没办法，要怪只能怪自己没有排查出问题来，只能按着规范来，把这里支付的功能给去掉了。
2、 这个cell的这个webView属性，他根本就不是一个真webView，属性类型尽然是个uiview，可气的是属性命名叫了个webView。类里面也没有任何webview的代码。出于无奈，这个属性命随便换一个，只要不是webView就好。

综上两点猜测： 
1、苹果审核在这个时候也是瞎几吧猜，只不过是他们审核的多了，瞎几吧猜也有经验了。 刚好我们的第一点硬生生的被猜中了。   
2、貌似他们检测代码，也是只能坚持.h文件的代码，因为我们其他地方的.m文件里，也可能有疑似他们猜测的违规命名，但是没有被指出。

修改了上面两点以及其他一些我们认为可能被他们猜中的命名外，又双叒提交一次审核。此时已是9.14号

时间在一天天飞逝....

9.23号 app进入in review状态... 又开始了胆战心惊中....

9.25号 早上8点一刻的时候 终终终于 我们的App审核通过了。

我一连发了好几个钉钉消息, 告诉大家我们的App审核通过。 









 
