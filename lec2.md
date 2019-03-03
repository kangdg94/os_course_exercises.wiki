思考题

1.你理解的对于类似ucore这样需要进程/虚存/文件系统的操作系统，在硬件设计上至少需要有哪些直接的支持？至少应该提供哪些功能的特权指令？
答： 硬件要直接支持计时器触发的中断，支持TLB，支持硬盘读写。要提供的特权指令有，设置计时器指令、TLB写入指令、硬盘控制（或总线控制）指令。

2.你理解的x86的实模式和保护模式有什么区别？物理地址、线性地址、逻辑地址的含义分别是什么？
答： 实模式的地址空间极小，权限极高，主要执行系统程序；保护模式的地址空间很大，权限较低，主要执行用户程序。物理地址即访问RAM时总线所使用的地址，线性地址是逻辑地址变换得到的中间地址，逻辑地址是应用程序直接使用的地址。

3.你理解的risc-v的特权模式有什么区别？不同 模式在地址访问方面有何特征？
答： 

4. 理解ucore中list_entry双向链表数据结构及其4个基本操作函数和ucore中一些基于它的代码实现（此题不用填写内容）
-

5.对于如下的代码段，请说明":"后面的数字是什么含义
答： 这个结构是bit-field，叫做位域，每个成员的内容通过比特分配。比如gs_ss:16，就是这个成员使用16比特。而gd_s:1，就是这个成员只使用1个比特。

6.请问执行上述指令后， intr的值是多少？
答： 上述代码是胡写的，编译不能通过。

练习题
1.
# load GD_KDATA into %ds and %es to set up data segments for kernel
    movl $GD_KDATA, %eax #把全局地址GD_KDATA赋值给eax
    movw %ax, %ds #把eax低位赋值给ds
    movw %ax, %es #把eax低位赋值给es

    # push %esp to pass a pointer to the trapframe as an argument to trap()
    pushl %esp #保存esp

    # call trap(tf), where tf=%esp
    call trap #调用trap函数

    # pop the pushed stack pointer
    popl %esp #恢复esp

    # return falls through to trapret...
.globl __trapret
__trapret:
    # restore registers from stack
    popal #恢复所有通用寄存器

    # restore %ds, %es, %fs and %gs
    popl %gs
    popl %fs
    popl %es
    popl %ds #恢复四个段寄存器

    # get rid of the trap number and error code
    addl $0x8, %esp #在用户栈中弹出8字节
    iret #执行远返回，从异常中恢复

2.
利用宏进行复杂数据结构中的数据访问；
比如使用链表时，用宏来从链表中找到链表保存的节点
例如有 struct A {int i;link_node n;};
则可以 #define getA(n_ptr) ((A *)((int)(n_ptr) - &A::n))
利用宏进行数据类型转换；如 to_struct
课件中的宏to_struct方法与getA类似
常用功能的代码片段优化；如 ROUNDDOWN, SetPageDirty
比如变量交换，可用 #define _swapi(a,b) ({int t=a;a=b;b=t;0;})