Welcome to the ltk wiki! This is an ongoing effort based on my work using this fork. No guarantee that it will ever be close to complete nor that it actually will be correct. Use at your own peril.

As I am interested in writing a remote application, this will be the frame of this wiki. However, it should suffice to simply change `ltk-remote:with-remote-ltk <port>` to `ltk:with-ltk` and have the same application running locally. Suffice to say `should` is a dangerous word in a tutorial. However, you can always run the application remote-locally (i.e., on localhost).

# Building the first small (remote) application

## Creating our frame to add stuff to

First we want to define a function that starts our program. All it is supposed to do is start the program, and our ltk stuff and continue to call the creation routine for the gui:

```
(defun create-remote-view (&optional (port 8888))
   (ltk:with-remote-ltk port ()
       (create-main-view)))
```


