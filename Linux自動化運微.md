# 第一周

[學姊的筆記](https://github.com/NubletZ/myNotes#linux%E7%B3%BB%E7%B5%B1%E8%87%AA%E5%8B%95%E5%8C%96%E9%81%8B%E7%B6%AD-automatic-operation-and-maintenance-for-linux-system)

![image](https://user-images.githubusercontent.com/79733353/218900279-75b58ecd-cbc4-4009-aef8-106d7a92e62f.png)

[你在找的是 SRE 還是 DevOps](https://medium.com/kkstream/%E5%A5%BD%E6%96%87%E7%BF%BB%E8%AD%AF-%E4%BD%A0%E5%9C%A8%E6%89%BE%E7%9A%84%E6%98%AF-sre-%E9%82%84%E6%98%AF-devops-2ded43c2852)

[MG-Linux高端运维云计算就业班教学总监老王主讲[2022]](https://www.bilibili.com/video/BV1eV4y1J7cH/?p=1&vd_source=f74a220251f63c0d2381f8c51b2cbdee)



cluster(集群)

1.fault toleramce

2.porformahce
 > installatin

 > monitor

# IpV6從windows連接到Linux

首先，將電腦網路連接到自己的手機網路

並且，對手機及電腦進行測試，並確認是否能使用IpV6(我的遠傳是可以使用的)

[測試網站](https://test-ipv6.com/index.html.zh_TW)

當出現以下圖示，表示成功測試支援到IPV6了

![image](https://user-images.githubusercontent.com/79733353/218917885-a629a164-5807-4acc-90ed-1b7568418c64.png)

在設定網路介面卡

![image](https://user-images.githubusercontent.com/79733353/218918089-8532a096-3e18-4063-9e30-52df68aaa38d.png)

找到ipv6

![image](https://user-images.githubusercontent.com/79733353/218918253-8874f123-117f-4065-ba57-da5778cc4df9.png)

啟動httpd

```
systemctl start httpd
```
記得關掉防火牆
```
getenforce

setenforce 0

:查看防火狀態

systemctl status firewalld

2:暫時關閉防火牆

systemctl stop firewalld

3:永久關閉防火牆

systemctl disable firewalld

4:重啟防火牆

systemctl enable firewalld
```

如果你想使用 IPv6 訪問你的本地主機，你應該像這樣寫它[your IPv6]作為 URL。
如果您可以訪問它，那麼您可以登錄/註冊[dynv6](https://dynv6.com/)，轉到我的區域並創建一個新區域。

[我的dynv6](https://dynv6.com/zones/3654115/instructions)

![image](https://user-images.githubusercontent.com/79733353/218919026-038e3f1a-ed68-402a-ac19-e8d929ccfa9c.png)


嘗試使用給定的鏈接訪問您的網站，例如starjay3.dns.army。如果您可以通過它訪問您的網站，那就意味著您已經成功地使用[dynv6](https://dynv6.com/)託管了您的網站。但如果您沒有啟用HTTPS，您將只能通過 訪問您的網站HTTP。
