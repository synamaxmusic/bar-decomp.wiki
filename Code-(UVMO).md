Offset |  Length  | Description           
-------|----------|-----------------------
0x0000 | 0x4      | "`FORM`" header
0x0004 | 0x4      | Size of `FORM` chunk (this does not include the header and size bytes)
0x0008 | 0x4      | "`MODU`" header
0x000C | 0x4      | "`PAD `" header
0x0010 | 0x4      | Size of `PAD ` (always 0x4)
0x0014 | 0x4      | `00 00 00 00` (why is `PAD ` needed?)
0x0018 | 0x4      | "`COMM`" header
0x001C | 0x4      | Size of `COMM ` (always 0x28?)
0x0020 | 0x20     | `COMM` unknown array
0x003C | 0x4      | Abbreviated module name (4-character string)
0x0040 | 0x8      | More `COMM` stuff
0x0048 | 0x4      | `CODE` header
0x004C | 0x4      | Size of `CODE`
0x0050 | ...      | Start of actual code
...    | 0x4      | `MDBG` header
...    | 0x4      | Size of `MDBG` (always 0x20)
...    | 0x20     | Module's object filename (padded with zeros)
...    | 0x4      | `RELA` header (relocatable addresses)
...    | 0x4      | Size of `RELA`
...    | ...      | Array of `RELA` addresses
EOF    |          | End of file