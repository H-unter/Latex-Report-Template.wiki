> [!TIP]
> It is recommended that you mess around in Overleaf yourself before using this template to test the waters.

# Overleaf (browser)

Go to [Overleaf](https://www.overleaf.com/project) and make a new project. Either paste in my template or make your own. Use the web editor

Here is a [YouTube playlist](https://www.youtube.com/playlist?list=PLHXZ9OQGMqxcWWkx2DMnQmj5os2X5ZR73) that I found pretty informative. They're good videos, but there are a lot and you may opt to watch the video at 2x speed.

# Visual studio code (local)

## Helpful Videos

here are a couple nice resources:

[How to get LaTeX Workshop up and running inside vscode](https://www.youtube.com/watch?v=4lyHIQl4VM8&ab_channel=FedericoTartarini)


[More comprehensive guide if you have the time](https://www.youtube.com/watch?v=vIImoKpKWIo&ab_channel=VincentCodesFinance)


## Cleaning up Explorer Bar

A lot of the time the left hand side of your screen can get clogged up by all of the bloat files that latex creates. To address this go to `File > Preferences > Settings` and Search for `files:exclude` in the search at the top.
I configure it to ignore the file types I always ignore. For me I have added the following lines to my `files:exclude`
```
**/*.aux
**/*.fdb_latexmk
**/*.fls
**/*.lof
**/*.log
**/*.lot
**/*.out
**/*.synctex.gz
**/*.synctex(busy)
**/*.toc
```

