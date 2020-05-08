## giterate.sh

`./giterate.sh <source> <dest> <time> <chunks>`

Writes the source file at the provided destination in increments, or "chunks", with periodic commits.

### Arguments
- *source* : _string_

Path to file to read from.
- dest : _string_

Path to directory to write to.
- time : _integer_, Optional (default = 0)

Total time, in hours, for rewrite process. A value of 0 will recreate the source file with no delay.
- chunks : _integer_, Optional (default = 5)

Total number of chunks to write. This translates to how many commits occur within the time provided.