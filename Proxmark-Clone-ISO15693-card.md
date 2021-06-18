# Clone ISO15693 Card (are HF on Slix card)

### Requirements
* Card SLIX (iCode2) UID Changable
* Proxmark (in this case we used Proxmark3 RDV4.01 available [here](https://lab401.com/))
* Install requirements following there two guide: [installation](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/md/Installation_Instructions/Linux-Installation-Instructions.md) and [compilation](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/md/Use_of_Proxmark/0_Compilation-Instructions.md)

### Usage
* Open repo directory in proxmark3/client folder to execute ./proxmark3 /dev/ttyACM0
* `hf search`
* `hf 15 csetuid -u 'UID badge card'`