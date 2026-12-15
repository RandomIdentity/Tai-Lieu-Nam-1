## Compilation process of C program
![img.png](img.png)
![img_2.png](img_2.png)

Ví dụ với file main.c
```C
#include <stdio.h>

int main()
{
	int a = 0;
	int b = a + 5;
	
	printf("%i\n", b);
	
	return 0;
}
```

Vào folder chứa main.c, chạy lệnh sau trên CMD để generate **file assembly** main.s 
```
gcc -S main.c
```

main.s
```
	.file	"main.c"
	.def	___main;	.scl	2;	.type	32;	.endef
	.section .rdata,"dr"
LC0:
	.ascii "%i\12\0"
	.text
	.globl	_main
	.def	_main;	.scl	2;	.type	32;	.endef
_main:
LFB10:
	.cfi_startproc
	pushl	%ebp
	.cfi_def_cfa_offset 8
	.cfi_offset 5, -8
	movl	%esp, %ebp
	.cfi_def_cfa_register 5
	andl	$-16, %esp
	subl	$32, %esp
	call	___main
	movl	$0, 28(%esp)
	movl	28(%esp), %eax
	addl	$5, %eax
	movl	%eax, 24(%esp)
	movl	24(%esp), %eax
	movl	%eax, 4(%esp)
	movl	$LC0, (%esp)
	call	_printf
	movl	$0, %eax
	leave
	.cfi_restore 5
	.cfi_def_cfa 4, 4
	ret
	.cfi_endproc
LFE10:
	.ident	"GCC: (MinGW.org GCC-6.3.0-1) 6.3.0"
	.def	_printf;	.scl	2;	.type	32;	.endef
```

chạy lệnh sau trên CMD để generate **file object** main.o
```
gcc -c main.c
```

**File object** được viết dưới dạng nhị phân
Dưới đây là cấu trúc của 1 object file: 
![img_1.png](img_1.png)
- Object file header:
- Text segment


![img_3.png](img_3.png)

Linker sẽ gộp các object files lại để tạo thành **executable file**
![img_4.png](img_4.png)

The OS runs the Loader to begin execution
![img_5.png](img_5.png)

## Note
Quá trình chuyển từ **C source code files** sang **executable program** thường qua 2 bước: compiling and linking. Đầu tiên, compiler chuyển **source code** sang **object files** (*.o). Sau đó, **linker** sẽ gộp những object files này lại bằng các **statically-linked library** (thư viện liên kết tĩnh) và tạo thành **executable program**

B1: Compiler chuyển đổi các **compilation unit** (main.c,..) - preprocessed source file thành các object file.

Các function phải được khai báo trong các **compilation unit** để compiler biết sự tồn tại của chúng. Nếu main.c include point.h, compiler sẽ biết đến sự tồn tại của các function trong point.h khi nó biên dịch main.c

Khi **linker** hoạt động, nó cần biết definition của mỗi function, và mỗi function chỉ được định nghĩa duy nhất 1 lần, nếu có nhiều file chứa nhiều definition của cùng 1 function -> **linker** sẽ dừng và báo lỗi

About linkage:
- There is external linkage and internal linkage. By default, functions have external linkage, which means that the compiler makes these functions visible to the linker. If you make a function static, it has internal linkage - it is only visible inside the compilation unit in which it is defined (the linker won't know that it exists). This can be useful for functions that do something internally in a source file and that you want to hide from the rest of the program.

# References
- <a href = "https://www.youtube.com/watch?v=N2y6csonII4">Compiling, assembling, and linking</a> - Youtube  
- <a href = "https://stackoverflow.com/questions/5904530/how-do-header-and-source-files-in-c-work">How do header and source files in C work?</a> - StackOverflow
- <a href = ""> </a>