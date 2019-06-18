### After downloading the [prerequisites](https://github.com/brhaka/sfml-compiler/wiki/Prerequisites), follow this steps:

#### Atom:
1. Open the installer (**AtomSetup-x64.exe** probably).
2. Atom will automatically start, so just wait and than have fun!

#### MinGW:
1. Open the installer (**mingw-get-setup.exe** probably).
2. Click ***Install***.
3. Click ***Continue***.
4. After the download completes, click ***Continue***.
5. Than at the **MinGW Installation Manager** click on *Basic setup* and than at the right side, check ***mingw32-gcc-g++-bin***.
6. After that, go to ***Installation*** and click ***Apply Changes***.
7. Click ***Apply***.
8. After the download finishs, click ***Close***.
9. You can now close this window.
10. Open **Windows Explorer**, right click on ***This Computer*** and than ***Properties***.
11. At the top-left side, click ***Advanced System Settings***.
12. Click the ***Advanced*** tab.
13. Click ***Environment Variables***.
14. In **System variables** click on ***Path*** and than ***Edit***.
15. Click on ***New*** and paste **advanced system settings**
16. While there are windows, click ***Ok***.
17. MinGW is ready for sfml-compiler! You can check by running `g++ --version` on any CMD window.

#### SFML:
1. Unzip the downloaded file.
2. Enter result folder.
3. Enter ***SFML-2.5.1*** (SFML-*version*) folder.
4. Select all, than copy.
5. Go to ***C:/*** and create a folder called ***SFML***.
6. Enter ***SFML*** folder and ***paste***.

#### Package (sfml-compiler):
There are two ways of installing a package into Atom:
1. Open [Atom.io](https://atom.io/packages/sfml-compiler) and click on ***Install***
2. Open a CMD windows (any place) and run `apm install sfml-compiler`

### Now you can proceed to the [Configure sfml compiler inside Atom](https://github.com/brhaka/sfml-compiler/wiki/Configure-sfml-compiler-inside-Atom) page.