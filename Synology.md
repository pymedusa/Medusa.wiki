Since Medusa has switched to run on Python 3.6 and higher. Two synology (spk) packages have been created, that should work fine.
We recommend the usage of the package maintained by [BenjV](https://github.com/BenjV).

## Installation
1. Install the Python 3 package that can be found in the [SynoCommunity repository](https://synocommunity.com/package/python3) ([Which architecture?](https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model)).
2. Make sure to get the latest released package [here](https://github.com/BenjV/SYNO-packages).
Check the [readme.md](https://github.com/BenjV/SYNO-packages#readme) on BenjV/SYNO-packages repository for more information on which version to use on DSM version 7 and older.

## Configuration
1. Add the owner of the folder where you downloader puts its files, to the group "sc-download".
2. Also if you use "move files" in the PostProcessing then the owner of the folder where you move to must be added to the "sc-download" group.

An alternative (unsupported) package could be: [Synology NAS (alternative)](https://mega.nz/file/XxYC3Ybb#cdKtWua9x51afjJDeUt1cHKzvy0FH3vlPIGTogk_nSI)