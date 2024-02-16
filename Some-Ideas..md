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