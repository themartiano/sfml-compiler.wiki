### After downloading the [prerequisites](https://github.com/brhaka/sfml-compiler/wiki/Prerequisites), follow these steps:

#### Atom:
1. Run the downloaded installer.
2. Atom will automatically start when the installation is done.

#### MinGW:
1. Unzip the downloaded file (**MinGW.rar**), you can safely use **Extract Here**.
2. Copy result folder.
3. Go to **C:/** and paste it.
4. Open **Windows Explorer**, right click on ***This Computer*** and than ***Properties***.
5. At the top-left side, click ***Advanced System Settings***.
6. Click the ***Advanced*** tab.
7. Click ***Environment Variables***.
8. In **System variables** click on ***Path*** and than ***Edit***.
9. Click on ***New*** and paste **C:\MinGW\mingw32\bin\\**
10. Click ***Ok*** on the resulting windows.
11. MinGW is ready for sfml-compiler! You can check by running the `g++ --version` command.

#### SFML:
1. Unzip the downloaded file (**SFML.rar**), you can safely use **Extract Here**.
2. Copy result folder.
5. Go to **C:/** and paste it.

#### Package (sfml-compiler):
There are three ways you can install sfml-compiler, choose the one that best suits you:
1. Open [Atom.io](https://atom.io/packages/sfml-compiler) and click on ***Install***
2. Run `apm install sfml-compiler` command
3. Run `npm install sfml-compiler` command

### Now you can proceed to the [Configure sfml compiler inside Atom](https://github.com/brhaka/sfml-compiler/wiki/Configure-sfml-compiler-inside-Atom) page.