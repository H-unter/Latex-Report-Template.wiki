> [!TIP]
> It is recommended that you mess around in Overleaf yourself before using this template to test the waters.

# Overleaf (browser)

Go to [Overleaf](https://www.overleaf.com/project) and make a new project. Either paste in my template or make your own. Use the web editor

Here is a [YouTube playlist](https://www.youtube.com/playlist?list=PLHXZ9OQGMqxcWWkx2DMnQmj5os2X5ZR73) that I found pretty informative. They're good videos, but there are a lot and you may opt to watch the video at 2x speed.

# Visual studio code (local)

## Helpful Videos (optional)

here are a couple nice resources:

[How to get LaTeX Workshop up and running inside vscode](https://www.youtube.com/watch?v=4lyHIQl4VM8&ab_channel=FedericoTartarini)


[More comprehensive guide if you have the time](https://www.youtube.com/watch?v=vIImoKpKWIo&ab_channel=VincentCodesFinance)

## Setting it up

- [MikTex: ](https://miktex.org/download) open the MikTex Console after installation and go to `Updates > Check for updates > Update now`
- [Strawberry Perl: ](https://strawberryperl.com/) head to `Latest Release: ` and look for the `MSI` which will install it nicely using a wizard.  It looks dodgy but trust its safe, it is a well liked distribution of a popular programming language, Perl

Open up VScode and go to extensions, or use the `Ctrl + Shift + X` shortcut , type in `latex workshop` and install the one by James Yu. Optionally, you can also install `LaTeX Utilities` by tecosaur, it gives you nice things like word counts.

## Nice stuff to set up

A lot of the settings you would set up to make your report writing easier make working with normal code a bit worse, namely, enabling word wrap (so you don't have to spam enter when writing reports)

You can keep your settings to a "profile" in vscode, by clicking the cog in the bottom left and going to `profile > New Profile..` and unchecking everything except for settings (as the settings are the only thing you want to seperate from your default profile). This is completely optional though.

## Word wrap

`File > Preferences > Settings > Editor: Word Wrap` and select on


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
**/*.blg
**/*.bbl
```

