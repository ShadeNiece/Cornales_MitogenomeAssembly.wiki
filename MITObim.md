### Install MITObim
1. Install MIRA 4 (version 4.0.2).
```
cd /lustre/isaac/proj/UTK0032/sniece/mitobim
wget https://sourceforge.net/projects/mira-assembler/files/MIRA/stable/mira-4.0.2.tar.bz2/download
#will save as `download`
```
2. Install MITObin (version 1.9.1) wrapper and download the test data to make sure it runs properly before running your actual data.
```
git clone --recursive https://github.com/chrishah/MITObim.git
tar -xvzf testdata1.tgz #unzip testdata1 file
chmod a+x MITObim.pl #makes MITObim.pl executable
```
3. Test wrapper script to make sure it's installed properly
```
/lustre/isaac/proj/UTK0032/sniece/mitobim/MITObim/MITObim.pl
```
This should give a list of flags you can use