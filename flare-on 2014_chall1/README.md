# FLARE-ON 1 CHALL 2014

`#javascript #Steganography #python`  
Score: 8/10

After unzipping we have image and html page.  
![overview](images/ch1-overview.png)

Looking at the HTML that inlines the image, then viewing the PNG in hex.  
![hex view](images/ch1-hex-view.png)
![embedded php](images/ch1-embedded-php.png)

In HxD after `IEND` we see embedded PHP code wrapped in HTML; extract it.  
![python decode](images/ch1-python-decode.png)
![alphabet note](images/ch1-alphabet-note.jpg)

Some encoded data and loop, “abc” is the alphabet array and order is indexes of deobfuscated code.  
Decode from base64 one more time; POST has base64 again—decode that.  
![post decode](images/ch1-post-decode.png)
Something went wrong (hex and decimal ordinals), asked AI for help.  
![ai help](images/ch1-ai-help.png)

Decoded string: `a11DOTthatDOTjava5crapATflareDASHonDOTcom`  
Final Key: `a11.that.java5crap@flare-on[.]com`  
![flag](images/ch1-final-flag.png)

Helper: `script2-1.py` (same script as in the note).

