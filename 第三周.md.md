```
wget https://repo.anaconda.com/miniconda/Miniconda3-py310_23.1.0-1-Linux-x86_64.sh

bash Miniconda3-py310_23.1.0-1-Linux-x86_64.sh

/root/miniconda3/bin/conda config --set auto_activate_base false

vim .bashrc

export PATH=$PATH:/root/miniconda3/bin

conda init

conda create -n mypython3.10 python=3.10
```
![image](https://user-images.githubusercontent.com/79733353/223916169-7c2507f0-cec4-4541-8443-2289ed335536.png)
```
exit

su

conda activate mypython3.10

pip install git+https://github.com/openai/whisper.git 
```
用WINSCP去老師的載test_whisper，再去載一個沒字幕的MP4，全部放到虛擬機裡面(winSCP)，開另一個視窗
```
cd test_whisper/

cp gen.py ../

vim gen.py 失敗就在/home/zxcv/test_whisper/裡面修改(更改MP4的檔名，改成自己的)
```
喚回原本的視窗
```
sudo yum install epel-release

sudo yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm

sudo yum 安裝 ffmpeg ffmpeg-devel

cd /home/zxcv

gen.py

```








        