## Memory  
```        
 54000000 - BBFFFFFF files (~1744MB) - содержимое файлов      
 30000000 - 53FFFFFF saved processes (~604MB)       
 08048000 - 2FFFFFFF current running process (~670MB)       
 01080000 - 08000000 32 bit stack (117MB)            
 01000010 - 0107FFFF file descriptors (16 bytes each * 32K)     
                      { unused, address, length, unused }       
 01000000 - 0100000F stdin disk locator - хранит текущее смещение на диске                 
                      { logical sector (4 bytes), offset (2 bytes), unused }    
   201800 -   FFFFFF file names 6..14335 - имя файла с глобальным дескриптором 6..14335            
   201400 -   2017FF file name 5 - имя файла с глобальным дескриптором 5        
   201000 -   2013FF file name 4 - имя файла с глобальным дескриптором 4      
   200C00 -   200FFF file name 3 - - имя файла с глобальным дескриптором 3 ("/e820"), содержит часть bios информации             
   100000 -   200BF0 unused     
    80000 -    FFFFF BIOS      
    50000 -    7FFFF scratch buffer - хранит абсолютный путь файла после преобразования относительного в него.    
    40000 -    4FFFF stdin device buffer    
    20000 -    3FFFF process descriptors ( 16 * 4096 bytes each)    
                      offset len    description         
                      0x000  0x004  process address      
                      0x004  0x004  brk pointer     
                      0x008  0x004  saved stack pointer (first process only)    
                      0x00C  0x004  saved stack pointer     
                      0x010  0x004  forked?    
                      0x014  0x004  saved brk pointer       
                      0x018  0x004  child exit code      
                      0x01C  0x004  address of saved process memory    
                      0x020  0x004  length of process memory    
                      0x024  0x004  address of saved process stack   
                      0x028  0x004  length of saved process stack      
                      0x02C  0x01C  unused     
                      0x100  0x100  current directory    
                      0x200  x0E00  file descriptors 448 * 8 bytes each   
                                    { global_file_index, current_offset }     
    10800 -    1FFFF BIOS memory map  
    10000 -    107FF interrupt table      
     8E00 -     FFFF unused       
     7C00 -     8DFF code      
     7B00 -     7BFF Saved 32 bit registers while in 16 bit mode     
   < 7B00            real mode stack     
```