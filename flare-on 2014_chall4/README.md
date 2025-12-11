# FLARE-ON 4 CHALL 2014

`#pdf-parser #PDFStreamDumper`  
Score: 10/10

See the PDF structure/info.  
![pdf-parser](images/ch4-pdf-parser-summary.png)

Interesting objects `/JS` and `/JavaScript`. I rewrote `pdf_to_graph` (old script) to help; see GitHub link in original note.

Object 5 references object 6.  
Object 6 has `/FlateDecode` and `/ASCIIHexDecode` stream; initial decode failed.

Dump the raw stream and use PDFStreamDumper → Tools → Manual Filters.  
![menu](images/ch4-pdfstreamdumper-menu.png)
![load](images/ch4-load-stream.png)
Hit FlateDecode then ASCIIHexDecode.  
![steps](images/ch4-decoding-steps.png)
Deobfuscated JS appears.  
![decoded js](images/ch4-decoded-js.png)

Save content, beautify if needed.  
Convert shellcode via sandsprite shellcode_2_exe and run in scdbg.  
![upload](images/ch4-sandsprite-upload.png)
![params](images/ch4-scdbg-params.png)
Launch and let it run (`r`), review report.  
![output](images/ch4-scdbg-output.png)
![report](images/ch4-scdbg-report.png)

Set breakpoint `0x402361`, step, watch XOR and registers; buffer in EDX shows decoded flag bytes.  
![edx](images/ch4-edx-buffer.png)
Flag: **wa1ch.d3m.spl01ts@flare-on[.]com**  
![flag](images/ch4-flag.png)

