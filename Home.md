# Морской бой Remastered  
![F6yFDw](https://raw.githubusercontent.com/wiki/KirillBogatikov/BattleShipGame/images/F6yFDw.png)
Первая версия этой игры была выпущена аж 2 года назад, но потом ее постигла трагическая судьба - она была заброшена(  
Есесно и го**окод в приложений написан знатный, да и Java уже не 8 а 13... В общем пришло время обновить игрушку.  
План боевых действий:
- переработать UI (возможно даже на "нативный" OpenGL),
- реализовать мультиплеер по протоколу UDP,
- пофиксить баги,
- пофиксить баги, появившиеся после фикса багов,
- ~открыть RefactoringGuru~,
- ~закрыть RefactoringGuru~,
- ~запушить в мастер~.  
  
### Цель и правила игры  
Цель игры - победить соперника, потопив все его корабли раньше, чем он потопит ваши)  
На игровом поле должны быть расположены:
* 1 линкор (4 ячейки), 
* 2 крейсера (3 ячейки),
* 3 эсминца (2 ячейки),
* 4 торпедных крейсера (1 ячейка).  
  
Нельзя размещать корабли вплотную друг к другу (в т.ч. по диагонали). Таким образом, вокруг корабля должно быть пустое "поле" как минимум в 1 ячейку.  
  
Заранее положение кораблей соперника не известно - вы стреляете в слепую, прощупывая игровое поле. Если вы не попадаете в корабль - следующий ход передается сопернику. Если вы попали в корабль - разрушается та его часть, в которую вы попали. Когда разрушены все ячейки корабля - он считается потонувшим. 
  
### Целевая аудитория  
Да все, почему бы на халяву не потопить флот Белоруси (_тонкая шутка_)

### Экраны  
Нарисовал я [тут в Figma](https://www.figma.com/file/Leti1OrTFzuuKNUn6Stxqu/Untitled?node-id=0%3A1) экранчики, но для удобства пихну сюда (на фигму пойдут прошаренные):
![yUtr8A](https://raw.githubusercontent.com/wiki/KirillBogatikov/BattleShipGame/images/yUtrA8.png)  
![dnGa8T](https://raw.githubusercontent.com/wiki/KirillBogatikov/BattleShipGame/images/dnGa8T.png)  
![N0MoCR](https://raw.githubusercontent.com/wiki/KirillBogatikov/BattleShipGame/images/N0MoCR.png)  
![8ZTqPN](https://raw.githubusercontent.com/wiki/KirillBogatikov/BattleShipGame/images/8ZTqPN.png)  
![gL9QBp](https://raw.githubusercontent.com/wiki/KirillBogatikov/BattleShipGame/images/gL9QBp.png)  
![JuVYEK](https://raw.githubusercontent.com/wiki/KirillBogatikov/BattleShipGame/images/JuVYEK.png)  