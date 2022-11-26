# Yet-Another-Pawn-Json
A plugin for **Pawn** that allows you interacting with **JSON** objects, arrays and etc.
## Main features
* Creating JSON objects, arrays, numbers, floats, strings
* Parsing JSON from file or buffer
* Converting JSON from native to string
## Download
All releases always available at [Releases](https://github.com/PrimeRP-SAMP/json-plugin/releases) page.
## Installation
* Place **YAPJ.so** (_Linux_) or **YAPJ.dll** (_Win32_) in plugins folder.
* Append to **server.cfg**:
    * plugins **YAPJ.dll** (_Win32_)
    * plugins **YAPJ.so** (_Linux_)
* Place **YAPJ.inc** inside **pawno/include** folder (if using _pawno_ to build gamemode) (_Win32_)
* Include plugin header at the beginning of your gamemode:
    ```pawn
    #include <YAPJ>
    ```
## Compilation
* Windows
    * git clone --recursive https://github.com/PrimeRP-SAMP/json-plugin
    * Generate project files using CMake
    * Open YAPJ.sln
    * Build -> Build Solution
* Linux
    ```bash
    git clone --recursive https://github.com/PrimeRP-SAMP/json-plugin
    cd json-plugin
    cmake .
    make
    ```