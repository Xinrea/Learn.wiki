# Android日志系统驱动程序Logger

轻量级的日志系统，以驱动的形式实现在内核中，提供了Java和C/C++接口.

## 数据结构

```c
struct logger_entry {
	__u16		len;	/* length of the payload */
	__u16		__pad;	/* no matter what, we get 2 bytes of padding */
	__s32		pid;	/* generating process's pid */
	__s32		tid;	/* generating process's tid */
	__s32		sec;	/* seconds since Epoch */
	__s32		nsec;	/* nanoseconds */
	char		msg[0];	/* the entry's payload */
};
```

```c
struct logger_log {
	unsigned char *		buffer;	/* the ring buffer itself */
	struct miscdevice	misc;	/* misc device representing the log */
	wait_queue_head_t	wq;	/* wait queue for readers */
	struct list_head	readers; /* this log's readers */
	struct mutex		mutex;	/* mutex protecting buffer */
	size_t			w_off;	/* current write head offset */
	size_t			head;	/* new readers start here */
	size_t			size;	/* size of the log */
};
```
```c
struct logger_reader {
	struct logger_log *	log;	/* associated log */
	struct list_head	list;	/* entry in logger_log's list */
	size_t			r_off;	/* current read head offset */
};
```
## 详细描述
### logger_log
`logger_log`是最主要的数据结构

* `buffer`中保存着多条`logger_entry`

* `reader`中保存着正在读取日志的进程, 由`logger_reader`来描述

`buffer`作为环形缓冲区使用, 因此给定一个`offerset`, 需要取余来获得在`buffer`中的真实位置, logger中优化了取余操作:
```c
((n) & (log->size - 1))
```
当`log->size`为2^k时, 该与运算结果即为取余.

### logger_entry
`logger_entry`是记录的最小单位, 在`buffer`中, 一条记录的形式为:`logger_entry|priority|tag|msg`

注意, `logger_entry`最后`char msg[0]`中, `msg`指向的地址为`msg`自身所在的位置

记录中除去`logger_entry`结构体外的长度, 记录在`len`中

### logger_reader
* `log`指向欲读取的缓冲区, 由于Logger驱动程序会注册三个日志设备(类型: misc), 因此`reader`实际上有三种选择进行读取
* `list`包含`logger_log`中的list的条目, 也就是用于连接其他`reader`

## Logger驱动的初始化流程
### static int __init logger_init(void);
```c
static int __init logger_init(void)
{
	int ret;

	ret = init_log(&log_main);
	if (unlikely(ret))
		goto out;

	ret = init_log(&log_events);
	if (unlikely(ret))
		goto out;

	ret = init_log(&log_radio);
	if (unlikely(ret))
		goto out;

out:
	return ret;
}
```
* 初始化`log_main`
* 初始化`log_event`
* 初始化`log_radio`

### static int __init init_log(struct logger_log *log);
```c
static int __init init_log(struct logger_log *log)
{
	int ret;

	ret = misc_register(&log->misc);
	if (unlikely(ret)) {
		printk(KERN_ERR "logger: failed to register misc "
		       "device for log '%s'!\n", log->misc.name);
		return ret;
	}

	printk(KERN_INFO "logger: created %luK log '%s'\n",
	       (unsigned long) log->size >> 10, log->misc.name);

	return 0;
}
```
简单的注册了一下设备
