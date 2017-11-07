## Aho-Corasick
This addon can use the Aho-Corasick algorithm to match keywords.  
It's modified from [this project](https://github.com/jgrahamc/aho-corasick-lua). Related code is in AC.lua.  
In lua it creates many sub-strings and tables, which will consume much memory.  
But it at least uses little CPU when matching words.  

I managed to reduced memory usage by half. xD  

## Benchmark for ECFfilter
In ECFfilter related functions, most time consuming parts are:
* stringDifference();  
* keyword matching without AC algorithm.  

Each uses ~20% time.  
With AC enabled, keyword matching reduces to near zero if you don't have any regex words.  

Benchmarks done by luajit with my own setting and my chat history.  