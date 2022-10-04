User Guide: https://www.logitech.com/en-hk/promo/mxsetup.html

**結論：千萬不要買**

- 擁有這隻滑鼠的朋友意外地多，許多朋友表示Bluetooth連接不穩定
- 我個人是用於KVM連接一台Mac及一台Linux，不受這個問題影響
- 但連結Mac時，垂直捲軸的速度移動速度快得豈有此理，不受控制
- 必須安裝Logi Options+才可以解決問題
- 在KVM切換時，這問題必定會出現，要等幾秒才會回復正常，大概是Logi Options+處理慢了
- 橫軸的手感沒垂直的好
- Gesture按鈕超難按

在沒裝Logi Options+的情況下使用

1. Linux正常，滑鼠速度有點慢，但可以通過設定解決
2. Mac滑鼠速度慢，但可以通過設定解決
3. 但中軸的scrolling speed太快，在Mac的system perference中無法設定，橫軸則沒有問題

[ Fast Scrolling Fix for Logitech MX Master 3  - YouTube](https://www.youtube.com/watch?v=RJQxJbD_Zf0)

# Technical

```
$ xinput list
⎡ Virtual core pointer                    	id=2	[master pointer  (3)]
⎜   ↳ Virtual core XTEST pointer              	id=4	[slave  pointer  (2)]
⎜   ↳ Logitech MX Master 3                    	id=11	[slave  pointer  (2)]
⎣ Virtual core keyboard                   	id=3	[master keyboard (2)]
    ↳ Virtual core XTEST keyboard             	id=5	[slave  keyboard (3)]
    ↳ Power Button                            	id=6	[slave  keyboard (3)]
    ↳ Video Bus                               	id=7	[slave  keyboard (3)]
    ↳ Power Button                            	id=8	[slave  keyboard (3)]
    ↳ Sleep Button                            	id=9	[slave  keyboard (3)]
    ↳ USB Keyboard                            	id=10	[slave  keyboard (3)]
    ↳ Logitech MX Master 3                    	id=12	[slave  keyboard (3)]
```

```
$ xinput test 11
button press   9 
button release 9 
button press   8 
button release 8 
```

* * *
[Click and Touch 2](:/63e360aeb99440de8848cfac11b261fd)