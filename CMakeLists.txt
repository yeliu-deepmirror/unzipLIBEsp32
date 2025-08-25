cmake_minimum_required(VERSION 3.5)

idf_component_register(
	  SRCS
			"src/adler32.c"
			"src/infback.c"
			"src/inffast.c"
			"src/inflate.c"
			"src/inftrees.c"
			"src/unzip.c"
			"src/unzip.c"
			"src/zutil.c"
    INCLUDE_DIRS "src"
)
