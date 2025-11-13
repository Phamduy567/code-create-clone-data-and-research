# code-create-clone-data-and-research
The project simulates the system administration process when needing to quickly search for a specific event in thousands of log files. 

The program is written in **Java** (IntelliJ IDEA), consisting of two parts: 

1. **Create log**: Generate 3000 `log_dd_MM_yy.txt` files, each containing 20,000 lines. 

2. **Search**: Scan the entire file to find the string **"login by 99"**, write the results (file name, line number, content) to `ketqua.txt`. 

The program uses **multithreading** and **Memory-Mapped I/O** to increase processing speed, allowing searching tens of millions of log lines in just a few seconds.
