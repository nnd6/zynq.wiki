Welcome to the zynqberry wiki!

[[未整理]]
雑多な事柄
====
LinuxからPLへビットストリームを書き込む
------------------------------------
FPGAをLinuxからコンフィグするxdevcfgの使い方  
     http://nahitafu.cocolog-nifty.com/nahitafu/2018/01/index.html  
#### 基本形
```
cat ビットファイル > /dev/xdevcfg
```

但し… 

`バイトオーダーをスワップしなければならない(?)らしく、単純にbitファイルをcatで流し込んでもうまくいかないようです。`

```
#include <stdio.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
	unsigned long val = 0;
	const int FILESIZE = 1048576*16; // とりあえず16MBとする
	while(!feof(stdin)) { // FFFFFFFFが見つかるまで読み飛ばし
		unsigned char uc = fgetc(stdin);
		val = (val << 8) | uc;
		if(val == 0xffffffff) break;
	}
	unsigned long *buf = new unsigned long [FILESIZE];
	int bssize = fread(buf,1,FILESIZE,stdin);
	printf("Bit stream size = %d\n",bssize);
	for(int i=0;i<bssize/4;i++) {
		val = buf[i];
		buf[i] = ((val & 0xff) << 24) | ((val & 0xff00) << 8) | ((val & 0xff0000) >> 8) | ((val & 0xff000000) >> 24);
		if((i < 20) && (val == 0x665599aa)) printf("Found magic word %lx\n",val);
	}
	int xdevcfg = open("/dev/xdevcfg",O_RDWR);
	if(!xdevcfg) {
		printf("Can not open /dev/xdevcfg.\n");
		return 1;
	}
	write(xdevcfg,buf,bssize);
	close(xdevcfg);
	printf("Bit stream send\n");
}
```

これをfpgacfg.cppというファイル名で保存し、ZYNQ Linux上で

```
# g++ fpgacfg.cpp -o fpgacfg.elf
```

でコンパイルできます。

python support
============
polyphony