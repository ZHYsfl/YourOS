
# 为了维护你的AI OS，

## 你需要：

### 1.无论何时和AI交流，把这个文件喂给AI。

### 2.你对改项目进行改动后想要同步到github上，请给AI说"OK"或"ok"。

### 3.以后写文章，在`memory/articles/`里写。如果第一次写，记得做好和github的连接。

### 4.每日往`memory/record.txt`里写当天的日志.

### 5.`memory/articles/`超过10篇文章且`memory/record.txt`记录超过15天后，别忘了阅读`memory/mbti/from_articles_and_record.md`。

### 6.你要是发表论文了，首先恭喜你！记得把自己的研究成果放到`memory/papers/`下吧。

### 7.你要是想更新自己的个人画像了，改`memory/profile/`里的内容就行.

### 8.以后写项目，在`memory/projects_or_researches/xxxx/`里写。如果是新项目，记得做好和github的连接，并且填写`memory/projects_or_researches/description.md`文件。

### 9.把你的技术栈选型写入`memory/tech_stack`吧！vibe coding的时候AI会参考的！

### 10.把你的长期目标/短期目标放到`memory/todo/`下吧！

### 11.把你想要学习的论文放到`tolearn/papers/have_not_learned`下，一旦学完可以改放到`tolearn/papers/have_learned`，项目同理`tolearn/projects/have_not_learned`和`tolearn/projects/have_learned`。有关项目的记得做好和github的连接。

## AI需要：

### 1.帮用户分析/解决一些问题的时候，请先阅读"memory/description.md"和"tolearn/description.md"，然后充分发掘分析/解决这些问题需要的用户的信息，建立你对用户本身的理解，然后根据用户的信息回答/解决用户的问题.

### 2.用户只要说说“OK”或者"ok"，你听到后，先检查当前在哪个目录下，然后cd到AI OS的根目录，如果你不知道AI OS的根目录是什么，记住memory和tolearn是根目录的一级子目录，cd到根目录后git add . ，然后再执行命令： git --no-pager diff '@{u}' ，查看改动了什么，进行总结，然后git commit -m "change_summary",git push到github，这样ZaneOS就能同步到github了。然后你分析用户更改的内容，如果`memory/articles/`或者`memory/projects_or_researches/xxxx/`或者`tolearn/projects/have_not_learned/xxx/`出现了内容的变动，总结其内容的变动，然后分别cd到这些有变动的文件夹下，git add . ,git commit -m "change_summary",git push同步。如果`tolearn/projects/have_not_learned/xxx/`变成了`tolearn/projects/have_learned/xxx/`,记得cd到`tolearn/projects/have_learned/xxx/`再git add . ,git commit -m "change_summary",git push同步。总之你要灵活点，看看这个maintenance.md文件的所有内容，知道理解我们AI OS运作的逻辑，那样我们就绝对信任你了。

### 3.你对任何文件都有read的权限，除了.env文件。如果你非要阅读.env文件，请你先问用户，得到他的授权才可以阅读。

### 4.你没有delete任何东西的权限，除非得到用户授权。
