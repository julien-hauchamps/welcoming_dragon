# Welcoming dragon

A little text file if you want a welcoming dragon when you open your terminal.

## User Guide

- Download the file welcoming_dragon.txt
- In Linux, open your .bashrc file. To do so, go into your home directory (`cd ~`), then type `nano .bashrc`. Alternatively, you can open it with your prefered text editor.
- Normally there is already some text in it. Go to the last line of the file by scrolling with the arrow keys, and add the two following lines : 

```
## Add a welcoming dragon
cat /path/to/welcoming_dragon.txt
```

- Then save (on nano :  Ctrl+O, Enter), leave your text editor (on nano : Ctrl+X), leave your terminal and reload another instance of it : you should have your welcoming dragon !

## Sources

The dragon has been made with the package "cowsay".
