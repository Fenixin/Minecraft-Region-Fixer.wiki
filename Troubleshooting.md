# Troubleshooting

* **When I do something like:**

`region-fixer.exe C:\Users\It is me\MC\world`

**I get something like:**
```
Warning: The folder c:\users\It doesn't exist. I'll skip it.
Warning: The folder is doesn't exist. I'll skip it.
Warning: The folder me\MC\world doesn't exist. I'll skip it.**
```

**Solution:**

If your world has spaces in the path you have to write it between quotation marks like so:

`region-fixer.exe "C:\Users\It is me\MC\world"`

Every space means a new argument, that is why Region-Fixer says three times that those folder doesn't exist.

***

* **OMG a command line application? Are we in the 80's? I don't how to use a command line application!**

**Solution:**

First, since version 0.2.0 you can use a GUI instead a CLI (yep, a beautiful window with buttons and stuff). If you still want to use the CLI and don't know how, there are thousands of tutorials in the internets, search one and learn the very basic and you are set. Anyway the very basic thing needed to navigate in a command prompt is `cd`. Use it to change directory. Is the same thing as in the windows explorer when you double click a folder or press Up. to go to a directory use `cd Pictures`, to go up use `cd ..`
