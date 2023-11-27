## Windows用户如何使用vscode实现免密登陆？How can Windwos users use vscode to log in a server secretly. 
* 为了账号安全，推荐同学们采用密钥方式进行免密登陆。
### Step1 Install a VScode software as administrator.
VScode: https://code.visualstudio.com/

### Step2 Open your VScode on windows
* In the termianl windows of your vscode, type `ssh-keygen`; and always press `Enter` to complete the generation of your `id_rsa` and `id_ras.pub` files.

![image](https://github.com/connshaojunzhang/servers2/assets/81850060/da6c294f-c570-4881-b0c3-4ec9da265cf8)

* Then, you can open the folder management tools of VScode, and change the directory to your `user\.ssh` folder.

![image](https://github.com/connshaojunzhang/servers2/assets/81850060/4ae24a27-b879-4481-bb88-a28a2f0af96d)


* Specifically, using the folder management tool of VScode, you can open your user folder(your computer user name), then you can type `\.ssh`, after your username and then press "Open", to enter your `.ssh` folder, in which the `id_rsa` and `id_ras.pub` files have been saved in.

![image](https://github.com/connshaojunzhang/servers2/assets/81850060/8cb48c15-3984-4178-82f0-2cf9d0dda01e)

* In the .ssh folder, you will see those files, open the `id_ras.pub` file, and copy the contents in this file.

![image](https://github.com/connshaojunzhang/servers2/assets/81850060/076aba68-9e19-4a2c-afd8-b79663ccd201)

* Then login your server using password, and `cd ~/.ssh` (if you receive a no directory error, `mkdir -p ~/.ssh` ). Next, `vi authorized_keys` (if there is no `authorized_keys`, run this code `touch authorized_keys`, and then `vi` this file), and paste the contents of `id_ras.pub` file into, and finally save it and quit.

* Now, you can login your server account via secret key (Secure login).



