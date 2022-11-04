

# Markdown Template

---
{{< rawhtml >}}
  <script type="text/javascript">
    function writeDate(date) {
        const weekday = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri" , "Sat" ]

        const [month, day, year, dayOfWeek] = [date.getMonth()+1, date.getDate(), date.getFullYear(), date.getDay()];
        document.write(`<b><p># ${year}-${month.toString().padStart(2, '0')}-${day.toString().padStart(2, '0')} ${weekday[dayOfWeek]}</p></b>`)
        document.write("<p></p>")
    }
    for (var i in Array.from(Array(4).keys())) {
        const date = new Date()
        date.setDate(date.getDate() + parseInt(i))
        writeDate(date);
    }
  </script>
  
  {{< /rawhtml >}}

---

# Why?

我不喜歡用待辦事項軟件來管理工作，因為界面的設計是為清零而做的，不讓你遺忘任何工作，這是它的本質，但可悲的是在現實的層面上清零只是徒勞無功的事，我[受夠了](盲目清零，徒勞無功)。

現在都是用Joplin來做GTD式的工作管理，長遠的日程規劃則使用Trello及Google Calander，但短期內的日程計劃則放在Joplin內，上面的Script會自動生成四日的Markdown代碼，不用自己輸入，另外還有[4星期](:/c22dab83bf374112ac717c9bb1f37705)的範本。


