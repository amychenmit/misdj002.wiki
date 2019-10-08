同步 github 和 終端機

bq. create a new repository name it misdj003
複製 command line *一定要複製你自己的喔～輸入至終端機

<pre><code>echo "# misdj001" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/leanneshen1/misdj001.git
git push -u origin master</code></pre>

成功後 github 會有一個檔案『README』
git remote -v 可以看是否同步

把本機的東西持續同步到 github misdj001 的容器中

<pre><code>
git add .
git status
git commit -m"INIT"
git push -u origin master

#misdj 資料夾、db.sqlite3、manage.py 都更新到 github 了！
</code></pre>

bq. git add . --> .=all , add all file to 暫存區
git status --> 確定狀態
git commit -m"INIT" --> commit 提交, m"INIT" memo 做了什麼事情，之後就可以檢查：Ｄ！
https://gitbook.tw/chapters/using-git/add-to-git.html

bq. 如果是要上傳現存專案，則依照「push an existing repository from the command line」選項進行。
也就是 github 的指令『git push -u origin master』