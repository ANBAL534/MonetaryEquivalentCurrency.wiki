Welcome to the MonetaryEquivalentCurrency wiki!

I want this wiki to be a light guide in the process of configuration and launching the cryptocurrency, as the guide found in <https://cryptonotestarter.org/> has some holes worth describing here for the future, and the repository itself has issues that need to be fixed to compile under certain circumstances the coin.  

If you are looking in this guide to compile successfully your coin, open the above link and follow it's steps, bellow there are only aclarations until the end of that guide.  

## Name Your Coin  
`— in src/CMakeList.txt file — set_property(TARGET daemon PROPERTY OUTPUT_NAME "YOURCOINNAMEd")
Example: 
set_property(TARGET daemon PROPERTY OUTPUT_NAME "furiouscoind")
Note: You should also change the repository name.`  
1º That means, in CMakeList.txt file **inside** the src directory, there is other one in root, but that's not this one.  
2º where it says furiouscoind, my coin is MonetaryEquivalentCurrencyd. It allways have to end with a **d** there.  
3º You should at this point change the name of the github repository to your coin's name.  
  
## Emission Logic  
Play with the graph an the end of the section before changing these values, and don't change the emission formula unless you know what you are doing.  
  
## Networking  
`Network identifier — src/P2p/P2pNetworks.h`
`This identifier is used for network packages in order not to mix two different cryptocoin networks. Change all bytes to random values for your network:`
`const static boost::uuids::uuid CRYPTONOTE_NETWORK = { { 0xA1, 0x1A, 0xA1, 0x1A, 0xA1, 0x0A, 0xA1, 0x0A, 0xA0, 0x1A, 0xA0, 0x1A, 0xA0, 0x1A, 0xA1, 0x1A } };`  
The values at the end can be any random Hex value, I made an easy generator in java using only 1, 0, A, but can be any hex value.  
  
`Seed nodes — src/CryptoNoteConfig.h`
`Add IP addresses of your seed nodes. `
`Example: `
`const std::initializer_list<const char*> SEED_NODES = {`
  `"111.11.11.11:17236",`
  `"222.22.22.22:17236",`
`};`  
That is the IP of the VPS/Dedicated Server where this daemon will be running permanently, the end numbers after the ":" aka. port, is the `P2P_DEFAULT_PORT` you should have set before.  
  
## Genesis Block  
This is the tricky part, if you want your coin to be portable, you will have to compile these binaries for every system (Linux, Apple, Windows), ARM should be here, but it isn't, if you modify the files to make it compile in ARM before I do, please, let me know sending me a mail, doesn't matter how many years have passed since I wrote this: `anbal.mc@hotmail.com`  
  
### Changes I made to fix error of compilation
in `src/CMakeLists.txt` at line 64 you have to put `common` flag just before `System`, as stated in this issue: <https://github.com/cryptonotefoundation/cryptonote/issues/9> and fix: <https://github.com/cryptonotefoundation/cryptonote/pull/17>  
Changes at line 64  
Original: `target_link_libraries(ConnectivityTool CryptoNoteCore Common Logging Crypto P2P Rpc Http Serialization System ${Boost_LIBRARIES})`  
Modified: `target_link_libraries(ConnectivityTool CryptoNoteCore Logging Crypto P2P Rpc Http Serialization Common System ${Boost_LIBRARIES})`  
MonetaryEquivalentCurrency fork have this change.  
  
### *nix (Linux, Apple)  
I will post the terminal commands I wrote in my linux (Lubuntu 16.04 LTS), I doesn't have an Apple, but I think it's rather similar.  
  
Dependencies: gcc, g++, Boost, CMake  
`sudo apt update && sudo apt upgrade && sudo apt-get -y install gcc && sudo apt-get -y install g++ && sudo apt-get -y install cpp && sudo apt-get -y install cmake && sudo apt-get -y install libboost-all-dev`
  
That command will update and upgrade your system and download and install all the dependencies.  
  
Then, download the entire proyect to your system in a separate folder.  
`mkdir ~/Downloads/MEC  `  
`cd ~/Downloads/MEC  `  
`git clone https://github.com/ANBAL534/MonetaryEquivalentCurrency.git`  
`cd MonetaryEquivalentCurrency`  
`make`  
This will take a whole while. Then the executables will be in build/release/src/  
  
Remember to repeat this process using Linux 64b, 32b and apple. The executables are not the same.  
  
### Windows  
For Windows compiling, I had to install a virutal machine with Windows 7 Ultimate, and install old versions of:  
+ CMake 3.7.2
+ Boost 1.5.6
+ Visual Studio 12 2013
  
I installed everything at it's default locations.  
- Then entered at `C:\local\boost_1_56_0` and executed `bjam.exe`, and then, `b2.exe`.  
- Once they had finished, I copied `C:\local\boost_1_56_0` to `C:\boost_1_56_0`.  
- Later, in `C:\Users\Anibal\Downloads\` I downloaded the ZIP of the master branch of this repository (I didn't wanted to install git), and unzipped it.
- Entered the folder and Modified the `CMakeLists.txt`, the one in the root, **not** the one inside `src`. Added the following lines:  
  
Before:  
    
    110 if(STATIC)
    111     set(Boost_USE_STATIC_LIBS ON)
    112     set(Boost_USE_STATIC_RUNTIME ON)
    113 endif()
    
After:  
    
    110 if(STATIC)
    111     set(BOOST_ROOT C:/boost_1_56_0/)
    112     set(Boost_USE_STATIC_LIBS ON)
    113     set(Boost_USE_STATIC_RUNTIME ON)
    114     add_definitions(-DBOOST_ALL_NO_LIB)
    115 endif()
    
  
After all that, it's time to start the real compilation process.  
  
+ Open a `CMD` in the root of the folder (In my case: `C:\Users\Anibal\Downloads\MonetaryEquivalentCurrency`).   
+ Create a folder called `build` (`mkdir build`)  
+ Enter the folder (`cd build`)  
+ Make the project files (`make -G "Visual Studio 12 2013 Win64" ..`)  
+ Then, in the build folder, open the newly created Visual Studio Solution (In my case: `CryptoNote.sln`)  
+ That will open the Visual Studio IDE, once it finishes loading everything, press `F7` or go `Compile -> Compile Solution`  
+ It will take a whole while compiling. Go do something else.  
+ Once it finishes, you will find the executables under src/Debug (In my case: `C:\Users\Anibal\Downloads\MonetaryEquivalentCurrency\build\src\Debug`)  
  
There you go.  

