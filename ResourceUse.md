FOAM has a few key characteristics which make it ideally suited for resource constrained devices.  They are:
   1. High Performance
   2. Low Memory Use
   3. Speed of Application Development

1. High Performance

The following chart shows the performance of FOAM's DAO data-access-layer versus the standard IndexedDB and WebSQL API's.

Notice that the DAO is dramatically faster.  In these benchmarks, FOAM is, on average, a little over 100 times faster than competing API's.
My Samsung Series 3 Chromebook, which is 6-7 times slower than my Pixel Chromebook, is still about 15 times faster than the Pixel when it performs the same task using a DAO versus the Pixel uses IndexedDB.
We could take this even farther: even a 300Mhz single-core ARM processor using DAO's, would be faster than the fastest desktop running IndexedDB or WebSQL.


Inline images 2

2. Memory Use

Desktop GMail typically uses between 200-400M of memory.
Offline GMail for Chrome uses about 120M.  
Saturn Mail, written in FOAM, uses only 23M (when the memory cache is set to the equivalent size of the other email clients).
However, the base memory footprint for an empty HTML page is 19M, so above baseline, Saturn Mail uses only 4M, which is 25 to 100 times less than other Google email clients.

Also consider download size.  Saturn Mail's CRX (Chrome Extension) file is about 138k, and half of that is used for images.  Cr2bug, which has only one image, is only 86k!
And even with these incredibly small sizes, most of the file size is being used by the FOAM framework itself, not by the actual applications.
If FOAM were already part of the runtime environment, these applications would be much smaller.

Note that these applications, despite their small size, aren't sacrificing on features; both Saturn Mail and Cr2Bug have features not found in their larger counterparts.
