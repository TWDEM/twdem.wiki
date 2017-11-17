newsflash template 修改事宜
作一下記錄，免得自己也忘掉 XD

## 一、Template  blogger 主題改造
1. key word search "free blogger template", "free blogger theme", "responsive theme"

2. 挑選中意的模版，下載安裝測試看看

3. 安裝之前，記得先把原本使用的模版備份
![back_up](https://i.imgur.com/Rmt8Ewi.png)

![download](https://i.imgur.com/O0nOeLf.png)

4. 先看看是否能透過 blogger  後台的「版面配置」區進行直覺化的網誌區塊修改、移動或刪除。如果這邊作了更變仍無法改變網誌呈現出來的模樣，就必須直接進行主題 xml 檔案的修改。

5. "編輯 html"進入 xml 檔案線上編輯器 

![back_up](https://i.imgur.com/Rmt8Ewi.png)

![editor](https://i.imgur.com/undefined.png) 

template　會有點雜亂，因為其雜夾了 CSS, javascript, html 。因為不完全了解 js 寫法的用意，有時候只能透過前後測試的方式修改是否正確

xml 文件中原本出現 http:// 檢查是否能代換成 https://
文章連結　http 改成 https : 
主要是把表頭`<head></head> `之中的
`<link expr:href='data:blog.homepageUrl' rel='openid.delegate'/>`　改成 `<link expr:href='data:blog.homepageUrl.https' rel='openid.delegate'/>`

`<link expr:href='data:blog.url' rel='canonical'/> ` 改成
`<link expr:href='data:blog.url.https' rel='canonical'/>`

這樣𠩤本網站文章的連結會全部從 http:// 變成 https://



無圖之圖片檔更換

![](https://i.imgur.com/gkfv4Mx.png)

banner 與主標（待辦）

6. privacy badger 檢查（盡量把　template 當中不明不必要的網站連結與追蹤器拿掉，但可惡的 google , facebook 無所不在

7. SEO 優化
![SEO](https://i.imgur.com/LVMLpDX.png)

8. 行動服務（手機版）調整
因為現已採用響應式設計模版（Responsive desgin），其可支援各種尺寸的螢幕大小，故在 blogger 後台的「主題」行動服務部份，可直接選用
－「在行動裝置上顯示電腦版主題」此選項，而不必採用 blogger 另外提供的行動版主題。

![](https://i.imgur.com/cMdQp6i.png)



## 二、Cloudflare 設定
因 blogger 對於使用自定網域名並未支援 https 安全連線，故需多做此道手續，一方面配合瀏覧器加強安全連線的政策，一方面保護訪客用戶安裝。
請直接參考本篇：[BLOGGER 自訂網址套用 CLOUDFLARE FLEXIBLE SSL 設定全流程](https://www.techcoke.com/2017/01/blogger-cloudflare-flexible-ssl-https-step.html)

因已在「步驟一」完成主題模版檔案 xml 內容中的相關文章網址調整，故利用　https 已大多正常，但有部份老舊文章中的圖片或對外連結仍然透過 http:// 的不安全方式取得，這我也沒辦法囉

![](https://i.imgur.com/Pq0WZ3e.png)
