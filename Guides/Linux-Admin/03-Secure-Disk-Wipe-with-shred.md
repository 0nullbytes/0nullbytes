root@rescue ~ # shred -v -n 3 -z /dev/sda  
shred: /dev/sda: pass 1/4 (random)...  
shred: /dev/sda: pass 1/4 (random)...1.4GiB/1.8TiB 0%  
shred: /dev/sda: pass 1/4 (random)...3.0GiB/1.8TiB 0%  
shred: /dev/sda: pass 1/4 (random)...4.5GiB/1.8TiB 0%  
shred: /dev/sda: pass 1/4 (random)...6.1GiB/1.8TiB 0%  
shred: /dev/sda: pass 1/4 (random)...7.7GiB/1.8TiB 0%  
shred: /dev/sda: pass 1/4 (random)...9.2GiB/1.8TiB 0%  
shred: /dev/sda: pass 1/4 (random)...10GiB/1.8TiB 0% 

A command-line utility that overwrites files and/or disks multiple times with random data, making recovery very difficult. It can be used with options like `-n` to specify the number of overwrite passes and `-z` to add a final pass with zeros.
