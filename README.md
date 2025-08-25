unzipLIB
--------
Copyright (c) 2021 BitBank Software, Inc.<br>
Written by Larry Bank<br>
bitbank@pobox.com<br>

What is it?
-----------
An 'embedded-friendly' (aka Arduino) library to extract and decompress files from ZIP archives<br>
<br>

Why did you write it?
---------------------
I wanted to be able to unzip files on MCUs for various projects and I couldn't find any libraries that would do the job. The thing that prevents most Linux open source projects from running on embedded boards is their use of the file system and heap management. There is support for malloc/free on Arduino, but it's better to control how memory is used more directly (e.g. TCM vs FLASH vs DDR).
<br>

What's special about it?
------------------------
I designed the unzip library to not rely on malloc/free, but instead to have a fixed class/structure which could be managed by the user. I also removed the dependency on the file system and instead offer a set of callback hooks to allow zip files to be read from memory, SDCard or any media. These two features give it maximum flexibility to run on low end systems.
<br>

Feature summary:
----------------
- Runs on any MCU with at least 41K of free RAM<br>
- No external dependencies (including malloc/free, file system calls)<br>
- unzip API implemented in C and C++<br>
- ZIP files can come from RAM, FLASH, SDCard or any media by using callbacks<br>
- Decompress files by reading any sized chunk at a time (full sized buffer not needed)<br>
- Compiles on any target CPU<br>
<br>

Documentation:
--------------
Detailed information about the API is in the Wiki<br>
See the examples folder for easy starting points<br>
<br>


Example in ESP IDF
-----------------------------

```

// Callback functions needed by the unzipLIB to access a file system
// The library has built-in code for memory-to-memory transfers, but needs
// these callback functions to allow using other storage media
void* myOpen(const char* filename, int32_t* size) {
  FILE* myfile = fopen(filename, "rb");
  if (!myfile) {
    DMLOG("Failed to open %s\n", filename);
    return NULL;
  }
  struct stat st;
  if (stat(filename, &st) == 0) {
    *size = st.st_size;
  }
  DMLOG("opened %s %ld\n", filename, *size);
  return (void*)myfile;
}

void myClose(void* p) {
  ZIPFILE* pzf = (ZIPFILE*)p;
  FILE* f = (FILE*)pzf->fHandle;
  if (f) fclose(f);
}

int32_t myRead(void* p, uint8_t* buffer, int32_t length) {
  ZIPFILE* pzf = (ZIPFILE*)p;
  FILE* f = (FILE*)pzf->fHandle;
  return fread(buffer, sizeof(uint8_t), length, f);
}

int32_t mySeek(void* p, int32_t position, int iType) {
  ZIPFILE* pzf = (ZIPFILE*)p;
  FILE* f = (FILE*)pzf->fHandle;
  if (!f) return -1;
  return fseek(f, position, iType);
}

static void SaveUnzipedFile(ZIPFILE* _zip, const char* dest_file_name, int32_t file_size,
                            uint8_t* read_buffer, size_t read_buffer_size) {
  if (file_size == 0) {
    // this is a folder, create the folder
    mkdir(dest_file_name, 0775);
    DMLOG("[UNZIP] create folder %s\n", dest_file_name);
    return;
  }
  FILE* myfile = fopen(dest_file_name, "wb");
  if (!myfile) {
    DMLOG("[UNZIP] failed to create file %s.\n", dest_file_name);
    return;
  }
  if (unzOpenCurrentFile((unzFile)_zip->zHandle) != UNZ_OK) {
    DMLOG("[UNZIP] failed to open current file %s.\n", dest_file_name);
    return;
  }
  DMLOG("[UNZIP] unzip file %s of size %ld...\n", dest_file_name, file_size);

  // write the file to folder
  int32_t written_data = 0;
  while (1) {
    int read_count = unzReadCurrentFile((unzFile)_zip->zHandle, read_buffer, read_buffer_size);

    // return 0 if the end of file was reached
    // return <0 with error code if there is an error
    if (read_count == 0) {
      break;
    }
    if (read_count < 0) {
      DMLOG("[UNZIP] read file error %d\n", read_count);
      break;
    }

    // write the data to file
    fwrite(read_buffer, 1, read_count, myfile);
  }

  fclose(myfile);
  unzCloseCurrentFile((unzFile)_zip->zHandle);
}

int ScanZipFile(const char* filename, const char* dest) {
  ZIPFILE* _zip = malloc(sizeof(ZIPFILE));
  if (!_zip) {
    DMLOG("[UNZIP] Malloc failed.\n");
    return -1;
  }
  memset(_zip, 0, sizeof(ZIPFILE));

  char szComment[256], szName[256], destName[512];
  unz_file_info fi;

  _zip->zHandle = unzOpen(filename, NULL, 0, _zip, myOpen, myRead, mySeek, myClose);
  if (_zip->zHandle == NULL) {
    DMLOG("Error opening file\n");
    free(_zip);
    return -1;
  }
  // int rc = unzGetGlobalComment((unzFile)_zip->zHandle, szComment, sizeof(szComment));
  // DMLOG("Global comment: %s Files in this archive.\n", szComment);

  // create file read buffer
  size_t read_buffer_size = 1024;
  uint8_t* read_buffer =
      (uint8_t*)heap_caps_malloc(read_buffer_size, MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT);

  // zip.gotoFirstFile();
  unzGoToFirstFile((unzFile)_zip->zHandle);
  while (1) {  // Display all files contained in the archive
    if (unzGetCurrentFileInfo((unzFile)_zip->zHandle, &fi, szName, sizeof(szName), NULL, 0,
                              szComment, sizeof(szComment)) == UNZ_OK) {
      // DMLOG("   %s %ld %ld\n", szName, fi.compressed_size, fi.uncompressed_size);
      // save the file
      snprintf(destName, sizeof(destName), "%s/%s", dest, szName);
      SaveUnzipedFile(_zip, destName, fi.uncompressed_size, read_buffer, read_buffer_size);
    }
    if (unzGoToNextFile((unzFile)_zip->zHandle) != UNZ_OK) break;
  }
  int rc = unzClose((unzFile)_zip->zHandle);

  // clean file read buffer
  heap_caps_free(read_buffer);
  read_buffer = NULL;  // good practice to avoid dangling pointer

  free(_zip);
  return rc;
}

```
