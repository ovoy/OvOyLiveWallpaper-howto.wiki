* 請使用Live2D 2.0SDK開發. 2.1在我們的app會有相容性問題 (或者使用2.1, 但不要使用遮罩功能)
* 輸出的Texture請設定為1024，並分兩張輸出 texture_00, texture_01
* 請標記全身(body), 頭(head), 胸(chest), 腿(leg)以設定hit areas (collision detection), 並且另外用文字檔說明各個hit area的ID
* 先將畫布尺寸改成 (寬*高=1080*1920) 這就是手機的尺寸，再將模型擺入, 如此在手機上輸出的預設結果就是模型在畫布上的模樣
* 請不要使用繪畫模式的乘算與加算，目前Live2D SDK for Android不支援此功能，會完全變黑 http://www.live2d.com/usermanual/cubism2_cn/modeler/drawable-object/about.html
* 把表情檔(exp)與動作檔(mtn)分開並置於獨立的folder: /exp/, /mtn/ , 並請另外用文字檔說明各個EXP, MTN對應的動作表情