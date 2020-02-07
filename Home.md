## Block Group Format

+ Super Block      : start = 0,size = 1KB

+ Group Descriptor : start = 1,size = GD block 
   + GD = (32byte * numOfGroup + (byteOfBlock - 1)) / byteOfBlock

+ Block Bitmap     : start = 1+GD,size = 1 block

+ Inode Bitmap     : start = 2+GD,size = 1 block

+ Inode Table      : start = 3+GD,size = IT block
   + IT = (128byte * inodePerGroup) + (byteOfBlock - 1)) / byteOfBlock

+ Block Table      : start = 3+GD+IT
