# Build on Linux

# Build on Windows with QtCreator
1. Download [Qt installer](https://www.qt.io/download-qt-installer)
2. Run `qt-unified-windows-x64-4.5.1-online.exe`
3. Select Qt 5.15 with MSVC 2019 64-bit, MinGW 8.1.0 64-bit and QtCreator 9
![image](https://user-images.githubusercontent.com/910321/215496729-3e4bd630-831c-4d0e-8888-913f171c8444.png)
4. Start QtCreator
5. Open `edfbrowser.pro`
6. Press Ctrl + B to build

# Build on Windows with Visual Studio
1. Download [Visual Studio 2015 Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
2. Run vs_community_ENU.exe
3. Install Visual Studio
4. Download [Qt 5.6 (beta)](https://www.qt.io/download-qt-installer)
5. Install Qt with MSVC2015
6. Start Qt shell (Start Menu / All Apps / Qt 5.6 / Qt 5.6 32 bit for Desktop (MSVC2015))
7. Run generate_vs2015_project.bat
8. Start Visual Studio
9. Open the generated edfbrowser.vcxproj
10. Press F7 to build