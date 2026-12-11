# welcoming_dragon

A little text file if you want a welcoming dragon when you open your terminal.

## User Guide

- Download the dragon.txt file
- In Linux, open your .bashrc file. To do so, go into your home directory (`cd ~`), then type `nano .bashrc`. Alternatively, you can open with your prefered text editor the same file.
- Normally there is already some text in it. Go at the last line of the file, and add the two following lines : 

```
## Add a welcoming dragon
cat(/path/to/dragon.txt)
```

- Then save (on nano :  Ctrl+O, Enter, Ctrl+X), leave your text editor, leave your terminal and reload another instance of it : you should have your welcoming dragon !

## Sources

The dragon has been made with the package "cowsay".
