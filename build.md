config:	cancro_user_defconfig
build:	make ARCH=arm CROSS_COMPILE=arm-linux-androideabi- CONFIG_NO_ERROR_ON_MISMATCH=y O=./out