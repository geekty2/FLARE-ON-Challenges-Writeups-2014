# FLARE-ON 2 CHALL 2014

Score: 7/10  
Source: `2014_FLAREOn_Challenges.zip`

First check shows it’s .NET.  
![file info](images/ch2-file-info.png)

Run `Challenge1.exe` via dnSpy to see what’s happening inside.  
![dnSpy main](images/ch2-dnspy-main.png)

Under `InitializeComponent()` we see initialization where `btnDecode_Click()` is called.  
![handler call](images/ch2-handler-call.png)

Step through the loop watching `text` change; after the loop the flag is:  
![flag](images/ch2-flag.png)

Flag: **3rmahg3rd.b0b.d0ge@flare-on[.]com**

