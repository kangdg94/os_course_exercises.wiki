x86启动顺序
1. 段寄存器的字段含义和功能有哪些？
2. 描述符特权级DPL、当前特权级CPL和请求特权级RPL的含义是什么？在哪些寄存器中存在这些字段？对应的访问条件是什么？
3. 分析可执行文件格式elf的格式（无需回答）
答：
1. 段寄存器共16位。高13位是段表索引，第14位是段表选择位（0=GDT全局描述符表，1=LDT局部描述符表）,低2位是请求特权级别（OS一般使用0、1，用户程序一般用3）。
2. CPL是当前执行的代码的特权级，叫当前特权级，在CS的低两位。RPL是段选择子使用的权限，叫请求特权级，存在于段选择子的低两位，段选择子包括cs、ds、es、fs、gs、ss。DPL是一个段的可访问权限，叫描述符特权级，在该段的段描述符中。一般的访问条件是CPL,RPL<=DPL，对于ss是例外，要求CPL=RPL=DPL。

4.1 C函数调用的实现
关于pusha的说明（之所以贴这个是因为课件上的pushal指令的用法根本说不通）：

PUSHA/PUSHAD ── Push all General Registers
Opcode	Instruction	Clocks	Description
60	PUSHA	18	Push AX, CX, DX, BX, original SP, BP, SI, and DI
60	PUSHAD	18	Push EAX, ECX, EDX, EBX, original ESP, EBP, ESI, and EDI
Operation
IF OperandSize = 16 (* PUSHA instruction *)
THEN
	Temp ← (SP);
	Push(AX);
	Push(CX);
	Push(DX);
	Push(BX);
	Push(Temp);
	Push(BP);
	Push(SI);
	Push(DI);
ELSE (* OperandSize = 32, PUSHAD instruction *)
	Temp ← (ESP);
	Push(EAX);
	Push(ECX);
	Push(EDX);
	Push(EBX);
	Push(Temp);
	Push(EBP);
	Push(ESI);
	Push(EDI);
FI;


4.2 x86中断处理过程
1.x86/RV中断处理中硬件压栈内容？用户态中断和内核态中断的硬件压栈有什么不同？
2.为什么在用户态的中断响应要使用内核堆栈？
3.x86中trap类型的中断门与interrupt类型的中断门有啥设置上的差别？如果在设置中断门上不做区分，会有什么可能的后果?
答：
1. 用户态的压栈内容从底向上依次为：错误码，EIP寄存器，CS（代码段）寄存器，EFLAGS（标志位）寄存器。
2. 内核态的压栈内容从底向上依次为：错误码，EIP寄存器，CS（代码段）寄存器，EFLAGS（标志位）寄存器，ESP寄存器，SS（堆栈段）寄存器。
3. 因为对中断的处理都是由系统完成的。即使在用户态响应中断，也不应该占用用户的工作栈，所以使用内核堆栈是合理的。
4. 陷阱trap是指程序产生的软中断，而中断interrupt是指外部设备产生的硬中断，也叫外部中断。在响应中断时，都要查找IDT（中段描述符表）来寻找相应的函数。而中断门，就是IDT中的中断描述符，具有控制访问权限与提升中断函数权限的用处。如果中断门不做区分，会导致一些权限问题，比如本该忽视的中断仍然触发等。

4.3 练习四和五 ucore内核映像加载和函数调用栈分析
1. ucore中在kdebug.c文件中用到的函数read_ebp是内联的，而函数read_eip不是内联的。为什么要设计成这样？
答：
1. ebp是通用寄存器——栈基址寄存器。一来可以直接获得，二来如果进行函数调用会改变基址，由于上述原因，read_ebp应该内联。
2. eip是指令地址寄存器，并且不是通用寄存器，无法直接获得。但是在进行函数调用时可以恰好将下一条指令的地址存在栈中，所以可以进行一次函数调用，读出保存的地址。则读出的eip的值正好是read_eip返回后第一条指令的地址。

4.4 练习六 完善中断初始化和处理
1. CPU加电初始化后中断是使能的吗？为什么？
答：
1. 不是使能的。IF是EFLAGS寄存器的第9位，1为使能，0为禁用使能，而EFLAGS的初值为00000002H，即IF初始为0。初始化后中断不是使能的，原因是中断的处理需要IDT的参与（IDTR初值为0），但是IDT是由操作系统负责构建的，在刚初始化时，操作系统尚未载入，不存在有效的IDT，所以中断应该禁用使能。

开放思考题
1. 在ucore/rcore中如何修改lab1， 实现在出现除零异常时显示一个字符串的异常服务例程？
2. 在lab1/bin目录下，通过objcopy -O binary kernel kernel.bin可以把elf格式的ucore kernel转变成体积更小巧的binary格式的ucore kernel。为此，需要如何修改lab1的bootloader, 能够实现正确加载binary格式的ucore OS？ (hard)
3. GRUB是一个通用的bootloader，被用于加载多种操作系统。如果放弃lab1的bootloader，采用GRUB来加载ucore OS，请问需要如何修改lab1, 能够实现此需求？ (hard)
4. 如果没有中断，操作系统设计会有哪些问题或困难？在这种情况下，能否完成对外设驱动和对进程的切换等操作系统核心功能？
答：
1. 在intel 80386处理器中，除零异常对应的异常号是0，只要在处理编号为0的异常时，输出一个字符串即可。
2. 在ELF中，存储了段的加载地址，运行地址，重定位表，符号表等信息，在读入时也需要专用的elf loader。而bin格式下没有任何附加信息，所以需要将关键的信息写入bootloader中，使bootloader在读取bin文件时将数据读到正确的位置。
3. GRUB不是一个简单如bootloader的引导程序，而是一个带有GUI的多功能引导程序，支持很多种引导方式，可以设置配置文件引导系统，也可以在GRUB的CLI中输入指令引导系统。由于GRUB能够很好的支持ELF，对于lab1，假设用户已经预先安装了GRUB，就只需要去掉bootloader，并在内核镜像前添加一个Multiboot Header，就可以直接使用GRUB引导系统启动了。
4. 中断的用处有：系统调用（软中断）、处理异常（处理器中断）、响应外设（硬中断）。如果没有中断，在暂不考虑安全性的前提下，仍然可以比较简单的完成系统调用的操作。而响应外设就必须要通过跨进程或进程内周期性检测的方法了。而处理异常会十分困难，或者说关键不在于处理，而是从异常中恢复，如果没有了中断，出现异常的进程可能就只好被杀死，也就没法恢复了。
