### Windows (PuTTY)

[This video should explain what you need to know.](https://www.youtube.com/watch?v=1wQ8wQfa7lw)

The `passwords.txt` file contain your user password.

### Convert to ppk Format

![](http://linux-sxs.org/images/openssh.putty.0.jpg)

The `dkl3.key` file is your private key. However, it needs to be converted to PuTTY Public Key format.

1. At the Windows side, [download puttygen.exe from Putty website.](http://the.earth.li/~sgtatham/putty/latest/x86/puttygen.exe)
2. Execute puttygen.exe
3. Click File->Load Private Key, load the file "dkl3.key" from Step 5.
  * Enter the passphrase if you used it in step 2.
4. Now the key has been loaded as in the figure above.
  * Hit the button "Save private key".
  * The converted key would be saved as "dkl3.ppk".

![](http://linux-sxs.org/images/openssh.putty.1.jpg)

http://linux-sxs.org/networking/openssh.putty.html

### Linux

Unpack the encrypted 7z archive. You will know the password.

Inside it will be `passwords.txt`. This contains the passwords you need. Destroy this file after reading it.

Since it is your first time using the private key, set the correct permissions on it to keep it safe.

```
chmod 600 dkl3.key
```

Next, from the same folder, run this command (you can use this command any time in the future to log in):

```
ssh -i dkl3.key dkl3@ec2-52-34-101-240.us-west-2.compute.amazonaws.com
```

It will ask you for a password, found in `passwords.txt`. Now you will be logged in to a Linux shell.