Use `grab` to grab a slice of memory e.g:
```
grab x, #7c0:#0000 #1000
```
Write to that slice of memory using `write`
```
write x, byte #0A #AB #00 #01    ; Writes 4 bytes to x's current offset
write x, "This is a string" #0A #0D    ; Writes a string to memory with carriage return and new line bytes
write x, word #AA55                    ; Writes a word value to x
```

Use `flush` to output the slice of memory to a file:
```
flush x, "myfile.bin"
```

Use `rw` to rewind in the memory slice, and `ff` to move forward in the memory slice
```
rw x, dword[3]           ; Go back by 3 double words (or 12 bytes)
ff x, word[5]            ; Fast forward x by 5 words (or 10 bytes)
ff x, end                ; Fast forward x to the end of its slice
rw x, start              ; Rewind x back to the beginning

y = "This is a string"
ff x, len y              ; Fast forward x by the length of the string y
```
Use `set` to move to a specific point in the memory slice. This can be from 0 to size - 1.
Where size is the size of the slice.
```
set x, #100
```

Use `get` to get the base or current offset of memory slice
```
let b = get x:base               ; Gets the base of x
let o = get x:offset             ; Gets current offset in x
```
