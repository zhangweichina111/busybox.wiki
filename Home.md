Welcome to the busybox wiki!

源代码获得：
git clone https://github.com/zhangweichina111/busybox.git

编译 配置

make menuconfig  这个可以配置带调试符号的版本 busybox_unstripped

这样可以使用gdb调试

make
 
可以得到两个可执行文件  busy_box 和 busybox_unstripped

使用命令 busy_box 或者 busybox_unstripped ash 可以实验busy_box是否能够运行


关于busybox的整体架构

http://blog.chinaunix.net/uid-20564848-id-73422.html

关于busybox的结构调整

http://blog.chinaunix.net/uid-20564848-id-73423.html