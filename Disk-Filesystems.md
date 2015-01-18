Supported features
==================

This table lists the features currently implemented for the disk filesystems supported by the Dragon Tools library. The library will throw a <code>NotImplementedException</code> if an application tries to use an unsupported feature.

| Feature                      | DragonDos | OS-9 | FLEX | RS-DOS  |
|------------------------------|-----------|------|------|---------|
| List files                   | yes       | yes  | yes  | yes     |
| Check file existence         | yes       | yes  | yes  | yes     |
| Read file                    | yes       | yes  | no   | no      |
| Write file                   | yes       | no   | no   | no      |
| Delete file                  | yes       | no   | no   | no      |
| Rename file                  | yes       | no   | no   | no      |
| Get free space               | yes       | yes  | no   | yes     |
| Create directory             | n/a       | no   | n/a  | n/a     |
| Delete directory             | n/a       | no   | n/a  | n/a     |
| Create filesystem            | yes       | no   | no   | no      |
| Check sector allocated       | yes       | yes  | no   | yes     |
| Check filesystem consistency | yes       | yes  | no   | yes     |

The filesystem is hosted in a virtual disk.  These virtual disk formats are currently supported.

| Virtual disk format | Read | Write |
|---------------------|------|-------|
| VDK                 | Yes  | Yes   |
| JVC / DSK           | Yes  | Yes   |
| HFE                 | Yes  | Yes   |

