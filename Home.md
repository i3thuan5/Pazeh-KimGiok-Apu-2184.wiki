---
tags: Pazeh
---
# 2184
OCR檔案：https://www.dropbox.com/sh/qswmdiml8c20d7w/AABs3P8vHN3GbgfAeyz7fHFLa?dl=0
excel表:https://docs.google.com/spreadsheets/d/1okFIV-jjsR0b9QZMzqrjfWlF73wnPADfTIuQUlKdmuI/edit#gid=0


## 咱ê目標

希望有一ê電子辭典，有法度查詞、查例句0
- Pazéh 潘金玉Apu
- Pazéh 李 中研院
- Kaxabu Bizu
- Kaxabu 句型篇


### 今仔日目標
- Apu網站
  - [ ] 潘金玉Apu資料整理做excel
  - [ ] 音檔切好
  - [ ] 網站先有法度查例句

### excel

| 編號 | Pazeh         | 華語        | 頁數 |
| ---- | ------------- | ----------- | ---- |
| 120  | nah meken aku | 我 不 要 吃 | 8    |




| 音檔 | 開始編號 |
| ---- | ---- |
| 001  | 1    |
| 002  | 11   |
| 003  | 18   |



## OCR
### 鬥OCR軟體
https://github.com/tesseract-ocr/tesseract
```
sudo add-apt-repository ppa:alex-p/tesseract-ocr-devel
sudo apt-get update
sudo apt-get install tesseract-ocr tesseract-ocr-chi-tra tesseract-ocr-eng
```
### 轉做OCR會當處理ê png格式
```
pdfimages -png 潘金玉等.\ 2005.\ 《巴宰族母語錄音2184句》書籤.pdf too
```
得著
```
.
├── too-000.png
├── too-001.png
├── too-002.png
├── too-003.png
├── too-004.png
...
├── too-109.png
├── too-110.png
└── 潘金玉等. 2005. 《巴宰族母語錄音2184句》書籤.pdf
```
### 仝款ê圖毋免
因為1檔案有2頁![](https://i.imgur.com/G5lQ9uJ.png)，有2檔案是kāng-khuán--ê。有`md5sum *| less`驗證過
```
mkdir iah -p
ls too-*[02468].png | xargs -I '{}' -n 1 convert -crop 50%x100% '{}' iah/'{}'%d.png
rename 's/.png0//g' iah/too-*
rename 's/0.png1/1/g' iah/too-*
rename 's/2.png1/3/g' iah/too-*
rename 's/4.png1/3/g' iah/too-*
rename 's/4.png1/5/g' iah/too-*
rename 's/6.png1/7/g' iah/too-*
rename 's/8.png1/9/g' iah/too-*
cp too-000.png iah/
cp too-001.png iah/
```

### 辨識
```
# tesseract -l eng+chi_tra tiles0.png kiatko
ls iah/*.png | xargs -P 4 -I '{}' -n 1 tesseract -l eng+chi_tra '{}' '{}'-kiatko
```