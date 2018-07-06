After creating your ProcessWire site, install the module the usual way and follow the instructions on the module's config page.  

You need to create the dataset template manually. TODO...  

Ensure that your ProcessWire installation and the underlying database meets the encoding and indexing requirements of your data. Their default settings probably won't work for you if you store materials in languages other than English. See [Encoding.md](https://github.com/mtwebit/DataSet/blob/master/Encoding.md) for more details.  
Certain PHP installations (e.g. PHP-FPM on Alpine linux) also have some problems with iconv() routines. Ensure that you are using glibc and not other libc implementations.  

PW 3.0.62 has a bug and needs manual fix for conditional hooks.
See [this issue](https://github.com/processwire/processwire-issues/issues/261) for a fix or upgrade to the latest dev.
