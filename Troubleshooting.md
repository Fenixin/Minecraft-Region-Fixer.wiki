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
* **When I try to run Region Fixer using python nothing happens, like this:**
```
C:\region-fixer.exe "C:\Users\It is me\MC\world"
C:\>
```

**Solution:**

Most probably python is not in your PATH and that means that Windows doesn't know how to run the regionfixer script.
Give a look to this

`region-fixer.exe "C:\Users\It is me\MC\world"`

Every space means a new argument, that is why Region-Fixer says three times that those folder doesn't exist.
