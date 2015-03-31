Here's a great description of the DttSP filters:  
[http://kc.flex-radio.com/KnowledgebaseArticle50437.aspx](http://kc.flex-radio.com/KnowledgebaseArticle50437.aspx)

This message quotes Bob, NH4Y, talking about testing the dttsp filters.

[http://mail.flex-radio.biz/pipermail/flexradio_flex-radio.biz/2007-October/019052.html](http://mail.flex-radio.biz/pipermail/flexradio_flex-radio.biz/2007-October/019052.html)

[http://flexradio.flex-radio.narkive.com/dUks42BP/powersdr-filter-bandwidth](http://flexradio.flex-radio.narkive.com/dUks42BP/powersdr-filter-bandwidth)

This talks about changing the FFT buffer size.  You can set the buffer size with the environment variable SDR_DEFSIZE or the commandline argument --buffsize= .  it has to be a power of two, up to 4096 (the default is 1024).

Once --buffsize is greater than DEFSPEC (4096) the program will coredump in correctIQ(). DEFSPEC could be increased to 8192, but no higher as the data will exceed the size of a UDP packet (sdr_shell and anything else that uses getSpectrum would also have to be changed).

I have a 48khz audio adapter on my 10M SoftRock 6.2 and with a buffsize=4096, I can't hear signals right on the edge of the filter.

Smaller input bandwidth will give better resolution (48khz vs 192khz).

The filters can be seen by listening to noise, as suggested in:

[http://mail.flex-radio.biz/pipermail/flexradio_flex-radio.biz/2007-October/019052.html](http://mail.flex-radio.biz/pipermail/flexradio_flex-radio.biz/2007-October/019052.html)

The test commands I used were:
>setTEST 3  
>setRunState 4  
>setSpectrumType 2 1  
