### 1. clone wiki repo
`git clone https://github.com/pollord/WorkPlace.wiki.git`
![image](https://raw.githubusercontent.com/wiki/pollord/workplace/images/clone.png)
### 2.mkdir images
`$ cd WorkPlace.wiki/`  
`$ mkdir images`
### 3. add imgs to local repo
`cp clone.png images/`  
`git add -A`  
`git commit -m "add clone.png"`  
`git push`  
### 4. use imgase
`![image](https://raw.githubusercontent.com/wiki/[username]/[repositary]/[xx.png])`  
`![image](https://raw.githubusercontent.com/wiki/[username]/[repositary]/[img_dir]/[xx.png])`  
`as ![image](https://raw.githubusercontent.com/wiki/pollord/workplace/images/clone.png)`  
